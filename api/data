// =====================================================================
// 【診断版】所要時間の計測ログ付き /api/data
// -----------------------------------------------------------------------
// 「受信者だけ、案件が表示できない（通信に時間がかかっています…）」原因の切り分け用。
// 通常版からの変更点は次の3つだけ（返す内容・認証の動作は同じ）。
//   1. 各処理の所要時間を、Vercelのログに「[診断]」付きで出力する
//   2. GAS呼び出し2か所に20秒のタイムアウトを付ける
//      （どちらが詰まったかを特定するため。超えた場合は504を返す）
//   3. タイムアウト時の専用エラー応答を追加
// ログには、所要時間・ステータスのみを出力する（トークン・メール・LINEuserIdは出さない）。
// 原因が分かったら、通常版（元のdata.js）に戻すか、必要な部分だけ残すこと。
// =====================================================================

// =====================================================================
// /api/data
// -----------------------------------------------------------------------
// 案件詳細データを取得するための中継API。
//
// 【認証の仕組み】
// ブラウザから受け取るのは「IDトークン」（GoogleまたはLINEが署名した
// 本人確認情報）。メールアドレスやLINEuserIdを自己申告で受け取ることは
// しない（申告値は誰でも偽装できるため）。
// このAPI（サーバー側）がIDトークンをGoogle/LINEのサーバーで検証し、
// 「検証済みのメールアドレス／LINEuserId」だけをホワイトリスト照合に使う。
//
// 【2種類の認証方式（いずれか1つを送る）】
// ①googleIdToken（GoogleのIDトークン）
//     …通常ブラウザで開いた場合。Sign In With Googleで取得。
//     tokeninfoエンドポイントで、発行元・対象クライアント・有効期限・
//     メール確認済みかを検証する。
// ②lineIdToken（LIFFのIDトークン）
//     …LINEアプリ内蔵ブラウザで開いた場合。liff.getIDToken()で取得。
//     LINEのverifyエンドポイントで、発行元・対象チャネル・有効期限を検証する。
//   Googleログインは、LINEアプリ内蔵ブラウザではブロックされてしまう
//   既知の制限があるため、この経路を別途用意している。
//
// 【必要なVercel環境変数】
//   GAS_URL                … 案件共有GASのURL
//   MAIN_APP_GAS_URL       … メインアプリGASのURL
//   SHARE_API_SECRET       … 両GASへの呼び出しに付ける共有シークレット
//   GOOGLE_CLIENT_ID       … Googleログインのクライアントid
//                            （ブラウザ側 config.js の GOOGLE_CLIENT_ID と同じ値）
//   LINE_LOGIN_CHANNEL_ID  … LIFFを使うLINEログインチャネルのID
//                            （LIFF IDの「-」より前の数字）
//
// 【2つのGASプロジェクトを呼び分けている点に注意】
// ①GAS_URL（案件共有GAS）        …トークンから案件データ本体を取得する。
// ②MAIN_APP_GAS_URL（メインアプリGAS）…ホワイトリスト照合のみ行う。
//
// 【操作ログ（サーバー側で記録）】
// 「案件ページ開封」「認証失敗」「案件未発見」は、本人確認の結果が確定する
// このAPIの中から、案件共有GASの操作ログシートへ記録する。
// 以前はブラウザから /api/log-action へ送っていたが、ブラウザが送る内容
// （誰が・どの案件か）は偽装できてしまうため、サーバー側記録に移した。
//   ・記録するユーザー名・メール・LINEuserIdは、すべてサーバーが検証して
//     確定した値（ブラウザの申告値は使わない）。
//   ・IDトークンの検証に失敗したリクエスト（偽造・期限切れ・でたらめな値）は
//     ログに記録しない。誰でも送れるため、記録するとログシートを
//     埋められてしまうから。記録するのは、GoogleまたはLINEに実在する
//     アカウントだと確認できた後の結果だけ。
//   ・記録はwaitUntilで応答後に行うため、ページの表示を遅らせない。
//     記録に失敗しても、ページの表示には影響しない（コンソールにだけ出す）。
//
// 【速度改善：待ち時間の重なりを最大化している】
// 「案件データ取得（案件共有GAS）」は本人確認の結果に依存しないため、
// 最初に開始しておき、本人確認（IDトークン検証 → ホワイトリスト照合）と
// 並行して進める。ただし、案件データをブラウザへ返すのは、本人確認が
// すべて成功した後だけ（未認証のユーザーにデータが渡る隙は無い）。
// =====================================================================

import { waitUntil } from "@vercel/functions";

const GOOGLE_TOKENINFO_URL = "https://oauth2.googleapis.com/tokeninfo";
const LINE_VERIFY_URL = "https://api.line.me/oauth2/v2.1/verify";
const VERIFY_TIMEOUT_MS = 8000;

const INVALID_LOGIN_MESSAGE = "ログイン情報が無効か、有効期限が切れています。ページを開き直してください。";

// 【診断用】GAS呼び出しのタイムアウト（ミリ秒）。画面側の30秒より短くして、
// 「どのGASで詰まったか」をVercelのログで判別できるようにしている。
const GAS_TIMEOUT_MS = 20000;

// 【診断用】経過時間をログに出す（label：処理名、startedAt：基準時刻）
function logTiming_(label, startedAt, extra) {
  console.log(`[診断] ${label}: ${Date.now() - startedAt}ms${extra ? " / " + extra : ""}`);
}

// 【診断用】fetchに、タイムアウトと所要時間ログを付けたもの。
// 戻り値は通常のfetchと同じPromise（ログは別の流れで出すため、呼び出し側の処理は変わらない）。
// ログに出す時間は「応答ヘッダーを受け取るまで」の時間。
function timedFetch_(label, url, options) {
  const startedAt = Date.now();
  const promise = fetch(url, { ...options, signal: AbortSignal.timeout(GAS_TIMEOUT_MS) });
  promise.then(
    response => logTiming_(label, startedAt, `status=${response.status}`),
    err => logTiming_(label, startedAt, `失敗=${err.name}`)
  );
  return promise;
}

// ステータスコード付きのエラーを作る（handler末尾のcatchで、そのまま応答に使う）
function createHttpError(message, status) {
  return Object.assign(new Error(message), { status: status });
}

// -------------------------------------------------------------
// GoogleのIDトークンを検証し、検証済みのメールアドレスを返す。
// tokeninfoエンドポイントは、署名・有効期限の検証をGoogle側で行う。
// ここでは加えて、発行元（iss）・対象クライアント（aud）・
// メール確認済み（email_verified）を自分で確認する。
// -------------------------------------------------------------
async function verifyGoogleIdToken(idToken, expectedClientId) {
  let response;
  try {
    response = await fetch(`${GOOGLE_TOKENINFO_URL}?id_token=${encodeURIComponent(idToken)}`, {
      signal: AbortSignal.timeout(VERIFY_TIMEOUT_MS)
    });
  } catch (err) {
    throw createHttpError("Google認証サーバーとの通信に失敗しました。時間をおいて再度お試しください。", 502);
  }

  if (response.status >= 500) {
    throw createHttpError("Google認証サーバーでエラーが発生しました。時間をおいて再度お試しください。", 502);
  }
  if (!response.ok) {
    throw createHttpError(INVALID_LOGIN_MESSAGE, 401);
  }

  const info = await response.json();
  const isValidIssuer = info.iss === "accounts.google.com" || info.iss === "https://accounts.google.com";
  const isNotExpired = Number(info.exp) * 1000 > Date.now();
  const isEmailVerified = info.email_verified === true || info.email_verified === "true";

  if (info.aud !== expectedClientId || !isValidIssuer || !isNotExpired || !isEmailVerified || !info.email) {
    throw createHttpError(INVALID_LOGIN_MESSAGE, 401);
  }

  return String(info.email).trim().toLowerCase();
}

// -------------------------------------------------------------
// LINEのIDトークンを検証し、検証済みのLINEuserId（sub）を返す。
// verifyエンドポイントは、署名・有効期限・対象チャネルの検証をLINE側で行う。
// ここでは加えて、発行元（iss）・対象チャネル（aud）を自分でも確認する。
// -------------------------------------------------------------
async function verifyLineIdToken(idToken, expectedChannelId) {
  let response;
  try {
    response = await fetch(LINE_VERIFY_URL, {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body: new URLSearchParams({ id_token: idToken, client_id: expectedChannelId }),
      signal: AbortSignal.timeout(VERIFY_TIMEOUT_MS)
    });
  } catch (err) {
    throw createHttpError("LINE認証サーバーとの通信に失敗しました。時間をおいて再度お試しください。", 502);
  }

  if (response.status >= 500) {
    throw createHttpError("LINE認証サーバーでエラーが発生しました。時間をおいて再度お試しください。", 502);
  }
  if (!response.ok) {
    throw createHttpError(INVALID_LOGIN_MESSAGE, 401);
  }

  const info = await response.json();
  if (info.iss !== "https://access.line.me" || info.aud !== expectedChannelId || !info.sub) {
    throw createHttpError(INVALID_LOGIN_MESSAGE, 401);
  }

  return String(info.sub);
}

// -------------------------------------------------------------
// 操作ログを案件共有GAS（操作ログシート）へ記録する。
// fields：{ email, lineUserId, verifiedUserName, actionName, caseNo, detail }
//   ※ email / lineUserId / verifiedUserName は、サーバーが検証して確定した値だけを渡すこと。
// 応答を待たせないよう、記録の完了は waitUntil に任せる。
// -------------------------------------------------------------
function writeAccessLog(gasUrl, secret, fields) {
  const logPromise = fetch(gasUrl, {
    method: "POST",
    headers: { "Content-Type": "text/plain" },
    body: JSON.stringify({ action: "logAction", secret: secret, ...fields })
  })
    .then(response => response.json())
    .then(result => {
      if (result.status !== "success") {
        console.error("❌ 操作ログの記録に失敗しました:", result.message);
      }
    })
    .catch(err => console.error("❌ 操作ログの記録に失敗しました:", err));

  waitUntil(logPromise);
}

export default async function handler(req, res) {
  if (req.method !== "POST") {
    return res.status(405).json({ error: "このAPIはPOSTメソッドのみ受け付けます" });
  }

  const { token, googleIdToken, lineIdToken } = req.body || {};
  const GAS_URL = process.env.GAS_URL;
  const MAIN_APP_GAS_URL = process.env.MAIN_APP_GAS_URL;
  const SHARE_API_SECRET = process.env.SHARE_API_SECRET;
  const GOOGLE_CLIENT_ID = process.env.GOOGLE_CLIENT_ID;
  const LINE_LOGIN_CHANNEL_ID = process.env.LINE_LOGIN_CHANNEL_ID;
  const t0 = Date.now(); // 【診断用】このリクエストの開始時刻

  if (!token) {
    return res.status(400).json({ error: "共有トークンが指定されていません" });
  }
  if (!googleIdToken && !lineIdToken) {
    return res.status(401).json({ error: "ログインが必要です" });
  }

  // 使う認証方式に必要な環境変数だけを確認する
  const isGoogleAuth = !!googleIdToken;
  const verifierConfig = isGoogleAuth ? GOOGLE_CLIENT_ID : LINE_LOGIN_CHANNEL_ID;
  if (!GAS_URL || !MAIN_APP_GAS_URL || !SHARE_API_SECRET || !verifierConfig) {
    return res.status(500).json({
      error: "サーバー設定エラー: Vercel環境変数『GAS_URL』『MAIN_APP_GAS_URL』『SHARE_API_SECRET』『GOOGLE_CLIENT_ID』『LINE_LOGIN_CHANNEL_ID』のいずれかが読み込めていません。Redeployを実行してください。"
    });
  }

  try {
    // -------------------------------------------------------------
    // ①案件データ取得（案件共有GAS）を最初に開始しておく。
    // 本人確認の結果を待たずに開始してよいのは、ブラウザへ返すのが
    // 本人確認の成功後だけだから。本人確認が先に失敗した場合に、
    // 取得結果が未処理のまま残ってエラー扱いにならないよう、
    // 何もしない catch を付けておく（後で await した時のエラーは通常どおり届く）。
    // -------------------------------------------------------------
    // 共有シークレットは、URLではなくリクエスト本文（POST）で渡す
    // （URLはアクセスログ等に残りやすいため）。応答の形式は従来と同じ。
    const gasPromise = timedFetch_("A:案件共有GAS(getCaseData)", GAS_URL, {
      method: "POST",
      headers: { "Content-Type": "text/plain" },
      body: JSON.stringify({ action: "getCaseData", secret: SHARE_API_SECRET, token: String(token) }),
      redirect: "follow"
    });
    gasPromise.catch(() => {});

    // -------------------------------------------------------------
    // ②本人確認：IDトークンを検証し、検証済みのメールアドレス／LINEuserIdを得る
    // -------------------------------------------------------------
    let verifiedEmail = "";
    let verifiedLineUserId = "";
    if (isGoogleAuth) {
      verifiedEmail = await verifyGoogleIdToken(String(googleIdToken), GOOGLE_CLIENT_ID);
    } else {
      verifiedLineUserId = await verifyLineIdToken(String(lineIdToken), LINE_LOGIN_CHANNEL_ID);
    }
    logTiming_("IDトークン検証 完了（開始からの累計）", t0, isGoogleAuth ? "Google" : "LINE");

    // -------------------------------------------------------------
    // ③ホワイトリスト照合（メインアプリGAS）
    // shareSecret：メインアプリGASが「案件共有アプリからの呼び出し」か確認するための値
    // -------------------------------------------------------------
    const authRes = await timedFetch_("B:メインアプリGAS(ホワイトリスト照合)", MAIN_APP_GAS_URL, {
      method: "POST",
      headers: { "Content-Type": "text/plain" },
      body: JSON.stringify({
        action: isGoogleAuth ? "verifyShareUser" : "verifyShareUserByLineId",
        payload: isGoogleAuth
          ? { email: verifiedEmail, shareSecret: SHARE_API_SECRET }
          : { lineUserId: verifiedLineUserId, shareSecret: SHARE_API_SECRET }
      })
    });

    const authResponseText = await authRes.text();
    logTiming_("B 本文取得まで完了（開始からの累計）", t0);
    let authData;
    try {
      authData = JSON.parse(authResponseText);
    } catch (parseError) {
      return res.status(500).json({
        error: "認証APIからの応答がJSONではありません。GASのアクセス権限が『全員』になっているか確認してください。",
        rawResponse: authResponseText.substring(0, 150)
      });
    }

    // 操作ログに記録する「誰が」。IDトークン検証で確定した値だけを使う
    const verifiedIdentity = { email: verifiedEmail, lineUserId: verifiedLineUserId };

    if (authData.status !== "success") {
      // 実在するGoogle/LINEアカウントだが、ホワイトリストに無い（または権限が無効）。
      // 誰が・どの案件で拒否されたかを記録する。
      const failMessage = authData.message || "このアカウントではアクセスできません";
      writeAccessLog(GAS_URL, SHARE_API_SECRET, {
        ...verifiedIdentity,
        actionName: "認証失敗",
        detail: `token=${token} / ${failMessage}`
      });

      // 案件データ取得の結果は、認証失敗の場合は一切使わず捨てる
      return res.status(403).json({ error: failMessage });
    }

    // -------------------------------------------------------------
    // ④本人確認がすべて成功したので、並行して取得しておいた案件データを扱う
    // -------------------------------------------------------------
    const gasRes = await gasPromise;
    const responseText = await gasRes.text();
    logTiming_("A 本文取得まで完了（開始からの累計）", t0);

    let data;
    try {
      data = JSON.parse(responseText);
    } catch (parseError) {
      return res.status(500).json({
        error: "GASからの応答がJSONではありません。GASのアクセス権限が『全員』になっているか確認してください。",
        rawResponse: responseText.substring(0, 150)
      });
    }

    // 案件共有GASがエラーを返した場合（HTTPステータスは200で返ってくる）
    if (data.error) {
      if (data.code === "NOT_FOUND") {
        // 共有トークンに対応する案件が無い。本人確認は済んでいるため、
        // 「誰が存在しない案件を開こうとしたか」を記録する。
        writeAccessLog(GAS_URL, SHARE_API_SECRET, {
          ...verifiedIdentity,
          verifiedUserName: authData.data && authData.data.userName ? authData.data.userName : "",
          actionName: "案件未発見",
          detail: `token=${token}`
        });
        return res.status(404).json({ error: data.error });
      }

      // それ以外（シート未検出・設定ミス等）はシステム側の問題。
      // 詳細はVercelのログにだけ残し、画面には一般的な文言を返す。
      console.error("❌ 案件共有GASがエラーを返しました:", data.error);
      return res.status(500).json({ error: "案件情報の取得に失敗しました。時間をおいて再度お試しください。" });
    }

    // 案件ページ開封を記録する。ユーザー名は、ホワイトリストに登録された
    // 正式な名前を使う（LINEプロフィールAPIは友だち未追加だと名前を取得できないため）。
    writeAccessLog(GAS_URL, SHARE_API_SECRET, {
      ...verifiedIdentity,
      verifiedUserName: authData.data && authData.data.userName ? authData.data.userName : "",
      actionName: "案件ページ開封",
      caseNo: data.caseNo || ""
    });

    logTiming_("全体完了（成功）", t0);
    res.setHeader('Content-Type', 'application/json; charset=utf-8');
    return res.status(200).json(data);

  } catch (error) {
    logTiming_("エラー終了（開始からの累計）", t0, `${error.name}`);

    // 【診断用】GAS呼び出しが20秒を超えた場合。どのGASかは、直前の[診断]ログで分かる
    if (error.name === "TimeoutError" || error.name === "AbortError") {
      return res.status(504).json({ error: "サーバー側の処理に時間がかかりました。しばらくしてから、もう一度お試しください。" });
    }

    // IDトークン検証のエラー（401/502）は、ステータス付きでそのまま返す
    if (error.status) {
      return res.status(error.status).json({ error: error.message });
    }
    return res.status(500).json({ error: "GAS通信エラー: " + error.message });
  }
}
