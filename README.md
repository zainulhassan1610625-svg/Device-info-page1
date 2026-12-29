<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Device Info</title>

<style>
body {
    background: #101827;
    color: white;
    font-family: Arial;
    text-align: center;
    padding: 25px;
}

.container {
    background: #1e293b;
    padding: 25px;
    border-radius: 15px;
    margin-top: 40px;
}

h1 {
    color: #38bdf8;
}

.info {
    background: #334155;
    padding: 15px;
    margin: 12px 0;
    border-radius: 10px;
}

</style>
</head>

<body>

<div class="container">

<h1>Device Info</h1>
<p>Welcome to our Device Information Page</p>

<div class="info" id="model">Device: Loading...</div>
<div class="info" id="screen">Screen: Loading...</div>
<div class="info" id="language">Language: Loading...</div>
<div class="info" id="timezone">Timezone: Loading...</div>

</div>

<script>
document.getElementById("model").innerText =
"Browser: " + navigator.userAgent;

document.getElementById("screen").innerText =
"Screen: " + screen.width + " x " + screen.height;

document.getElementById("language").innerText =
"Language: " + navigator.language;

document.getElementById("timezone").innerText =
"Timezone: " + Intl.DateTimeFormat().resolvedOptions().timeZone;
</script>

</body>
</html>
