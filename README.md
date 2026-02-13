<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Drishti ❤️</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    text-align: center;
    background: linear-gradient(135deg, #ff758c, #ff7eb3);
    overflow: hidden;
    color: white;
}

/* Countdown */
#countdown {
    position: absolute;
    top: 20px;
    width: 100%;
    font-size: 20px;
    font-weight: bold;
}

.container {
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
}

h1 {
    font-size: 2.5rem;
}

button {
    padding: 12px 25px;
    font-size: 18px;
    border: none;
    border-radius: 30px;
    cursor: pointer;
    margin: 10px;
    transition: 0.3s;
}

#yesBtn {
    background-color: #ff1e56;
    color: white;
}

#noBtn {
    background-color: white;
    color: #ff1e56;
}

.letter {
    display: none;
    padding: 40px;
    font-size: 20px;
    animation: fadeIn 2s ease-in-out;
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

/* Floating Roses */
.rose, .heart {
    position: absolute;
    font-size: 25px;
    animation: float 6s linear infinite;
}

@keyframes float {
    from { transform: translateY(100vh); opacity: 1; }
    to { transform: translateY(-10vh); opacity: 0; }
}
</style>
</head>

<body>

<div id="countdown">💖 Countdown to Valentine’s Day: Loading...</div>

<div class="container" id="question">
    <h1>Drishti ❤️<br>Will you be my Valentine this year?</h1>
    <div>
        <button id="yesBtn">Yes 💖</button>
        <button id="noBtn">No 🙈</button>
    </div>
</div>

<div class="letter" id="letter">
    <h1>To My Beautiful Drishti 🌹</h1>
    <p>
        From the moment you entered my life, everything changed in the most beautiful way.
        Your smile brightens my darkest days, your laughter is my favorite sound,
        and your presence makes my world complete.
        <br><br>
        You are not just beautiful — you are extraordinary.
        Your kindness, intelligence, and pure heart inspire me every day.
        Being with you feels like home, like peace, like magic.
        <br><br>
        I am grateful for every memory we create and every moment we share.
        You are my happiness, my strength, and my greatest blessing.
        <br><br>
        Today and always, I choose you.
        Happy Valentine’s Day, my love ❤️
    </p>
</div>

<script>
let yesBtn = document.getElementById("yesBtn");
let noBtn = document.getElementById("noBtn");
let question = document.getElementById("question");
let letter = document.getElementById("letter");

let size = 18;

/* YES grows when NO clicked */
noBtn.addEventListener("click", function() {
    size += 10;
    yesBtn.style.fontSize = size + "px";
    yesBtn.style.padding = (12 + size/2) + "px " + (25 + size/2) + "px";
});

/* Show letter */
yesBtn.addEventListener("click", function() {
    question.style.display = "none";
    letter.style.display = "block";
    startRoses();
    startHearts();
});

/* Floating roses */
function startRoses() {
    setInterval(() => {
        let rose = document.createElement("div");
        rose.classList.add("rose");
        rose.innerHTML = "🌹";
        rose.style.left = Math.random() * 100 + "vw";
        rose.style.animationDuration = (3 + Math.random() * 3) + "s";
        document.body.appendChild(rose);

        setTimeout(() => { rose.remove(); }, 6000);
    }, 400);
}

/* Floating hearts */
function startHearts() {
    setInterval(() => {
        let heart = document.createElement("div");
        heart.classList.add("heart");
        heart.innerHTML = "💖";
        heart.style.left = Math.random() * 100 + "vw";
        heart.style.animationDuration = (3 + Math.random() * 3) + "s";
        document.body.appendChild(heart);

        setTimeout(() => { heart.remove(); }, 6000);
    }, 300);
}

/* Countdown Timer to Feb 14 */
function updateCountdown() {
    const valentineDate = new Date("Feb 14, 2026 00:00:00").getTime();
    const now = new Date().getTime();
    const distance = valentineDate - now;

    if (distance < 0) {
        document.getElementById("countdown").innerHTML = "💖 Happy Valentine's Day Drishti 💖";
        return;
    }

    const days = Math.floor(distance / (1000 * 60 * 60 * 24));
    const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
    const seconds = Math.floor((distance % (1000 * 60)) / 1000);

    document.getElementById("countdown").innerHTML =
        "💖 Countdown to Valentine’s Day: " +
        days + "d " + hours + "h " + minutes + "m " + seconds + "s 💖";
}

setInterval(updateCountdown, 1000);
</script>

</body>
</html>
