
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mommy NOURHANE ♡</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  background:
    radial-gradient(circle at 50% 10%, #46202d 0%, transparent 45%),
    linear-gradient(145deg, #090909, #160e12, #080808);
  color: #f5eeee;
  font-family: Georgia, serif;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 22px;
}

.container {
  width: 100%;
  max-width: 430px;
  text-align: center;
  padding: 38px 25px;
  border: 1px solid #75404d;
  border-radius: 23px;
  background: rgba(18, 13, 16, .94);
  box-shadow: 0 0 50px #6c293b35;
  animation: appear 1.3s ease;
}

@keyframes appear {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.heart {
  font-size: 38px;
  color: #c77b8c;
  animation: beat 1.5s infinite;
}

@keyframes beat {
  50% { transform: scale(1.2); }
}

h1 {
  margin: 20px 0 12px;
  font-size: clamp(25px, 7vw, 34px);
  letter-spacing: 2px;
  color: #e8c4cc;
}

.subtitle {
  color: #a9959c;
  font-size: 11px;
  letter-spacing: 4px;
  margin-bottom: 32px;
}

.message {
  line-height: 2;
  color: #e7dce0;
  font-size: 17px;
  margin-bottom: 25px;
}

.separator {
  color: #b77b8b;
  margin: 22px 0;
}

.card {
  background: linear-gradient(135deg, #24171e, #171116);
  border: 1px solid #51313c;
  border-radius: 15px;
  padding: 21px;
  margin: 15px 0;
  transition: .3s;
}

.card:hover {
  transform: translateY(-4px);
  border-color: #c77b8c;
}

.card h3 {
  color: #cf899b;
  margin-bottom: 10px;
  letter-spacing: 1px;
}

.card p {
  color: #eee1e5;
  font-size: 16px;
}

.note {
  margin-top: 30px;
  padding: 18px 12px;
  border-top: 1px solid #51313c;
  color: #d69aaa;
  font-style: italic;
  line-height: 1.9;
}

footer {
  margin-top: 25px;
  color: #806d74;
  font-size: 11px;
  letter-spacing: 3px;
}
</style>
</head>

<body>

<div class="container">

  <div class="heart">♥</div>

  <h1>Mommy NOURHANE</h1>

  <div class="subtitle">MY FAVORITE PERSON</div>

  <div class="message">
    I love u so much ♡<br>
    nti my cutie patootie girlfriend<br>
    and my fav person.<br>
    You're my favorite person and my
    special someone, always ♡
  </div>

  <div class="separator">✧ ───── ♡ ───── ✧</div>

  <div class="card">
    <h3>Birthday ♡</h3>
    <p>19 March 2011</p>
  </div>

  <div class="card">
    <h3>Likes ✧</h3>
    <p>me and me and me ♡</p>
  </div>

  <div class="note">
    Last note:<br>
    nice lips I wanna kiss them 💋😋
  </div>

  <footer>
    MADE WITH LOVE ♥
  </footer>

</div>

</body>
</html>
