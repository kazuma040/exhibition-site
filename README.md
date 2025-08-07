# exhibition-site
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>バックオフィスDXPO 2025 - 展示ブースのご案内</title>
  <link rel="stylesheet" href="styles.css">
  <!-- Google Analytics 4埋め込み（あなたのG-XXXXXXを入れてください） -->
  <!-- <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXX"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'G-XXXXXXX');
  </script> -->
</head>
<body>
  <header class="hero">
    <h1>働き方を変える、人事DXの最前線</h1>
    <p>バックオフィスDXPO 2025｜東京ビッグサイト</p>
    <p>8月19日(月)〜20日(火)</p>
    <a href="#reservation" class="cta-button" onclick="trackReservationClick()">事前予約はこちら</a>
  </header>

  <section class="details">
    <h2>展示ブースのご紹介</h2>
    <p>従業員1000名以上の大手企業を中心に、複雑な業務課題に対応した<br>セミオーダー型DXクラウドを体験いただけます。</p>
    <ul>
      <li>✔ 制度変更に強い柔軟設計</li>
      <li>✔ 基幹システムとの自動連携</li>
      <li>✔ 多様なワークフローをかんたんに</li>
    </ul>
  </section>

  <section class="merit">
    <h2>来場する3つのメリット</h2>
    <ol>
      <li>1. 実機での操作体験ができる</li>
      <li>2. 貴社の業務にあわせた個別相談が可能</li>
      <li>3. 展示会限定の無料診断レポート進呈</li>
    </ol>
  </section>

  <section class="reservation" id="reservation">
    <h2>▼ 事前予約はこちら ▼</h2>
    <p>下記ボタンをクリックすると予約フォームへ遷移します。</p>
    <a href="https://example.com/reserve" target="_blank" class="cta-button" onclick="trackReservationClick()">予約フォームに進む</a>
  </section>

  <footer>
    <p>&copy; 2025 展示会ブース運営事務局</p>
  </footer>

  <!-- イベントトラッキング用スクリプト -->
  <script>
    function trackReservationClick() {
      if (typeof gtag === 'function') {
        gtag('event', 'reservation_click', {
          'event_category': 'CTA',
          'event_label': 'Reservation Button Clicked'
        });
      }
    }
  </script>
</body>
</html>

<!-- styles.css -->
<style>
  body {
    font-family: "Helvetica Neue", sans-serif;
    margin: 0;
    padding: 0;
    line-height: 1.6;
    color: #333;
    background-color: #f8f8f8;
  }

  .hero {
    background: #004080;
    color: white;
    text-align: center;
    padding: 60px 20px;
  }

  .hero h1 {
    font-size: 2.2em;
    margin-bottom: 10px;
  }

  .cta-button {
    display: inline-block;
    background: #ff6600;
    color: white;
    padding: 12px 24px;
    text-decoration: none;
    font-weight: bold;
    border-radius: 8px;
    margin-top: 20px;
  }

  section {
    padding: 40px 20px;
    max-width: 800px;
    margin: auto;
    background-color: white;
    margin-top: 20px;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  }

  section h2 {
    color: #004080;
    font-size: 1.5em;
  }

  ul, ol {
    padding-left: 1.2em;
  }

  footer {
    text-align: center;
    padding: 20px;
    font-size: 0.9em;
    color: #777;
  }

  @media screen and (max-width: 600px) {
    .hero h1 {
      font-size: 1.6em;
    }
    .cta-button {
      padding: 10px 16px;
    }
  }
</style>
