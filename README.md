
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EDUVOLVE | Education Reimagined</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #080d20;
    color: white;
}

header {
    background: #101a35;
    padding: 20px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    position: sticky;
    top: 0;
    z-index: 1000;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    color: #b69cff;
}

nav {
    display: flex;
    flex-wrap: wrap;
    gap: 17px;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 13px;
    cursor: pointer;
}

nav a:hover,
nav a.active {
    color: #b69cff;
}

.page {
    display: none;
    min-height: 75vh;
    animation: fade 0.5s;
}

.page.active {
    display: block;
}

@keyframes fade {
    from {opacity: 0; transform: translateY(10px);}
    to {opacity: 1; transform: translateY(0);}
}

.hero {
    min-height: 520px;
    padding: 100px 8%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    background:
    radial-gradient(circle at 20% 20%, #39246e, transparent 40%),
    radial-gradient(circle at 80% 80%, #123b60, transparent 40%),
    #080d20;
}

.tag {
    border: 1px solid #a78bfa;
    color: #c4b5fd;
    padding: 10px 20px;
    border-radius: 30px;
    margin-bottom: 25px;
}

.hero h1 {
    font-size: clamp(38px, 7vw, 75px);
    line-height: 1.2;
}

.hero h1 span {
    color: #a78bfa;
}

.hero p {
    max-width: 650px;
    color: #bdc8df;
    line-height: 1.8;
    margin: 25px 0;
}

.btn {
    display: inline-block;
    padding: 13px 27px;
    border: none;
    border-radius: 30px;
    background: #8b5cf6;
    color: white;
    text-decoration: none;
    cursor: pointer;
    margin: 7px;
    transition: 0.3s;
}

.btn:hover {
    background: #7043d1;
    transform: translateY(-3px);
}

section.content {
    padding: 65px 8%;
}

.heading {
    font-size: 35px;
    text-align: center;
    color: #c4b5fd;
    margin-bottom: 15px;
}

.subheading {
    text-align: center;
    color: #aab5ce;
    margin-bottom: 40px;
    line-height: 1.8;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 22px;
}

.card {
    padding: 28px;
    background: #131f3c;
    border: 1px solid #29395c;
    border-radius: 18px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-7px);
    border-color: #a78bfa;
}

.emoji {
    font-size: 38px;
    margin-bottom: 18px;
}

.card h3 {
    color: #c4b5fd;
    margin-bottom: 12px;
}

.card p {
    color: #b8c3d9;
    line-height: 1.7;
    font-size: 14px;
}

.about-box {
    background: #131f3c;
    padding: 35px;
    border-radius: 18px;
    line-height: 2;
    color: #c6cee0;
    max-width: 900px;
    margin: auto;
}

.center {
    text-align: center;
}

input, textarea, select {
    width: 100%;
    max-width: 450px;
    padding: 14px;
    margin: 9px 0;
    border-radius: 9px;
    border: 1px solid #465477;
    background: #131f3c;
    color: white;
    outline: none;
}

textarea {
    height: 120px;
}

.task-list {
    max-width: 450px;
    margin: 20px auto;
    list-style: none;
}

.task-list li {
    background: #192746;
    padding: 13px;
    margin: 10px 0;
    border-radius: 10px;
    display: flex;
    justify-content: space-between;
    gap: 10px;
    align-items: center;
}

.task-list button {
    background: #e65b79;
    color: white;
    border: none;
    padding: 7px;
    border-radius: 6px;
    cursor: pointer;
}

.quiz-box {
    background: #131f3c;
    max-width: 650px;
    padding: 35px;
    margin: auto;
    border-radius: 18px;
    text-align: center;
}

.option {
    display: block;
    width: 100%;
    padding: 14px;
    margin: 12px 0;
    border: 1px solid #59668a;
    background: #202e4e;
    color: white;
    border-radius: 9px;
    cursor: pointer;
}

.option:hover {
    background: #7043d1;
}

#quizResult {
    color: #c4b5fd;
    margin: 20px;
    font-size: 18px;
}

footer {
    text-align: center;
    padding: 30px;
    background: #060a17;
    color: #9ba9c5;
    line-height: 2;
}

@media(max-width: 750px) {
    header {
        flex-direction: column;
    }
    nav {
        justify-content: center;
    }
    .hero {
        padding: 75px 6%;
    }
    section.content {
        padding: 50px 6%;
    }
}
</style>
</head>

<body>

<!-- NAVIGATION -->

<header>
    <div class="logo">✦ EDUVOLVE</div>

    <nav>
        <a class="active" onclick="showPage('home',this)">Home</a>
        <a onclick="showPage('about',this)">About</a>
        <a onclick="showPage('explore',this)">Explore</a>
        <a onclick="showPage('ai',this)">AI Hub</a>
        <a onclick="showPage('planner',this)">Planner</a>
        <a onclick="showPage('quiz',this)">Quiz</a>
        <a onclick="showPage('career',this)">Careers</a>
        <a onclick="showPage('contact',this)">Contact</a>
    </nav>
</header>


<!-- PAGE 1: HOME -->

<div class="page active" id="home">

    <div class="hero">
        <div class="tag">✦ THE FUTURE OF LEARNING STARTS HERE</div>

        <h1>EDUCATION<br><span>REIMAGINED.</span></h1>

        <h2>Think Beyond. Learn Beyond. Become More.</h2>

        <p>
        Education is not just about textbooks and examinations.
        It is about discovering possibilities, developing skills
        and creating a better future.
        </p>

        <button class="btn" onclick="showPage('explore')">
        Explore Your Future →
        </button>
    </div>

    <section class="content center">
        <h2 class="heading">Welcome to a New Era ✨</h2>
        <p class="subheading">
        Where knowledge meets creativity and technology.
        </p>

        <div class="cards">
            <div class="card">
                <div class="emoji">💡</div>
                <h3>Think Creatively</h3>
                <p>Discover new ideas and develop imagination.</p>
            </div>

            <div class="card">
                <div class="emoji">🚀</div>
                <h3>Learn Smartly</h3>
                <p>Explore modern ways of learning.</p>
            </div>

            <div class="card">
                <div class="emoji">🌍</div>
                <h3>Grow Globally</h3>
                <p>Prepare yourself for future opportunities.</p>
            </div>
        </div>
    </section>
</div>


<!-- PAGE 2: ABOUT -->

<div class="page" id="about">

    <section class="content">
        <h1 class="heading">About EDUVOLVE</h1>
        <p class="subheading">A new vision for a new generation.</p>

        <div class="about-box">
            <h2>Who We Are</h2>
            <p>
            EDUVOLVE is an educational platform designed to
            transform the traditional learning experience.
            We believe that every student has unique talents,
            ideas and abilities.
            </p>

            <br>

            <h2>Our Vision</h2>
            <p>
            To create a world where education is creative,
            interactive, accessible and meaningful.
            </p>

            <br>

            <h2>Our Mission</h2>
            <p>
            To connect students with technology, knowledge,
            innovation and practical skills.
            </p>

            <br>

            <h2>Our Core Values</h2>
            <p>
            💡 Innovation | 🎨 Creativity |
            🌱 Growth | 🤝 Collaboration
            </p>
        </div>
    </section>
</div>


<!-- PAGE 3: EXPLORE -->

<div class="page" id="explore">

    <section class="content">
        <h1 class="heading">Explore Your Learning Universe 🚀</h1>
        <p class="subheading">
        Learning begins when curiosity has no limits.
        </p>

        <div class="cards">

            <div class="card">
                <div class="emoji">💻</div>
                <h3>Computer Science</h3>
                <p>Discover programming, web development
                and software technology.</p>
            </div>

            <div class="card">
                <div class="emoji">🔬</div>
                <h3>Science</h3>
                <p>Understand the world through experiments
                and discoveries.</p>
            </div>

            <div class="card">
                <div class="emoji">➗</div>
                <h3>Mathematics</h3>
                <p>Improve logical thinking and
                problem-solving skills.</p>
            </div>

            <div class="card">
                <div class="emoji">🎨</div>
                <h3>Creative Design</h3>
                <p>Explore graphic design, creativity
                and digital art.</p>
            </div>

            <div class="card">
                <div class="emoji">🗣️</div>
                <h3>Communication</h3>
                <p>Develop confidence, speaking
                and presentation skills.</p>
            </div>

            <div class="card">
                <div class="emoji">🌱</div>
                <h3>Life Skills</h3>
                <p>Learn leadership, teamwork
                and time management.</p>
            </div>

        </div>
    </section>
</div>


<!-- PAGE 4: AI HUB -->

<div class="page" id="ai">

    <section class="content">
        <h1 class="heading">AI Learning Hub 🤖</h1>
        <p class="subheading">
        Discover how artificial intelligence can
        support smarter learning.
        </p>

        <div class="cards">

            <div class="card">
                <div class="emoji">🧠</div>
                <h3>What is AI?</h3>
                <p>Artificial Intelligence enables machines
                to perform tasks that usually require
                human intelligence.</p>
            </div>

            <div class="card">
                <div class="emoji">📚</div>
                <h3>Smart Learning</h3>
                <p>Use digital learning tools to understand
                difficult topics and concepts.</p>
            </div>

            <div class="card">
                <div class="emoji">✍️</div>
                <h3>Creative Assistance</h3>
                <p>Explore ideas, organize notes and
                improve your learning process.</p>
            </div>

            <div class="card">
                <div class="emoji">🔐</div>
                <h3>Responsible AI</h3>
                <p>Protect privacy, check information
                and use AI ethically.</p>
            </div>

        </div>
    </section>
</div>


<!-- PAGE 5: STUDY PLANNER -->

<div class="page" id="planner">

    <section class="content center">
        <h1 class="heading">Your Study Planner 📅</h1>
        <p class="subheading">
        Plan today. Achieve tomorrow.
        </p>

        <div class="about-box center">
            <h2>Add Your Study Tasks</h2>

            <input type="text" id="taskInput"
            placeholder="Enter your study task">

            <br>

            <button class="btn" onclick="addTask()">
            + Add Task
            </button>

            <h3 style="margin-top:30px;">My Daily Goals</h3>

            <ul class="task-list" id="taskList"></ul>

            <p id="taskCount">Completed: 0</p>
        </div>
    </section>
</div>


<!-- PAGE 6: QUIZ -->

<div class="page" id="quiz">

    <section class="content">
        <h1 class="heading">Brain Boost Challenge 🧩</h1>
        <p class="subheading">
        Test your knowledge and challenge your brain!
        </p>

        <div class="quiz-box">
            <h3 id="question">Question appears here</h3>

            <div id="options"></div>

            <p id="quizResult"></p>

            <button class="btn" id="nextBtn"
            onclick="nextQuestion()">Next Question →</button>

            <h3 id="score"></h3>
        </div>
    </section>
</div>


<!-- PAGE 7: CAREER -->

<div class="page" id="career">

    <section class="content">
        <h1 class="heading">Career Compass 🎯</h1>
        <p class="subheading">
        Your future is full of possibilities.
        Discover different career paths.
        </p>

        <div class="cards">

            <div class="card">
                <div class="emoji">💻</div>
                <h3>Software Developer</h3>
                <p>Create applications, websites
                and software solutions.</p>
            </div>

            <div class="card">
                <div class="emoji">🤖</div>
                <h3>AI Engineer</h3>
                <p>Work with artificial intelligence
                and machine learning.</p>
            </div>

            <div class="card">
                <div class="emoji">🎨</div>
                <h3>UI/UX Designer</h3>
                <p>Design attractive and user-friendly
                digital experiences.</p>
            </div>

            <div class="card">
                <div class="emoji">🔬</div>
                <h3>Research Scientist</h3>
                <p>Discover new ideas through
                scientific research.</p>
            </div>

            <div class="card">
                <div class="emoji">📊</div>
                <h3>Data Analyst</h3>
                <p>Understand information and
                solve problems using data.</p>
            </div>

            <div class="card">
                <div class="emoji">🏢</div>
                <h3>Entrepreneur</h3>
                <p>Build innovative businesses
                and turn ideas into reality.</p>
            </div>

        </div>
    </section>
</div>


<!-- PAGE 8: CONTACT -->

<div class="page" id="contact">

    <section class="content center">
        <h1 class="heading">Let's Connect! 📩</h1>
        <p class="subheading">
        Your ideas and feedback help us grow.
        </p>

        <div class="about-box">
            <h2>Share Your Feedback</h2>

            <form id="contactForm">
                <input type="text" id="name"
                placeholder="Your Name" required>
                <br>

                <input type="email" id="email"
                placeholder="Your Email" required>
                <br>

                <textarea id="message"
                placeholder="Write your feedback..."
                required></textarea>
                <br>

                <button type="submit" class="btn">
                Submit Feedback
                </button>
            </form>

            <p id="feedbackResult"></p>
        </div>
    </section>
</div>


<!-- FOOTER -->

<footer>
    <h2 style="color:#b69cff;">✦ EDUVOLVE</h2>
    <p>Education Reimagined | Learn. Explore. Evolve.</p>
    <p>Designed for the learners of tomorrow.</p>
    <p>© 2026 EDUVOLVE. All Rights Reserved.</p>
</footer>


<!-- JAVASCRIPT -->

<script>

// PAGE NAVIGATION

function showPage(pageId, element) {

    document.querySelectorAll('.page').forEach(page => {
        page.classList.remove('active');
    });

    document.getElementById(pageId).classList.add('active');

    document.querySelectorAll('nav a').forEach(link => {
        link.classList.remove('active');
    });

    if(element) {
        element.classList.add('active');
    } else {
        document.querySelectorAll('nav a').forEach(link => {
            if(link.textContent.trim().toLowerCase() === pageId ||
            (pageId === 'ai' && link.textContent === 'AI Hub') ||
            (pageId === 'planner' && link.textContent === 'Planner') ||
            (pageId === 'career' && link.textContent === 'Careers')) {
                link.classList.add('active');
            }
        });
    }

    window.scrollTo(0,0);
}


// STUDY PLANNER

let completed = 0;

function addTask() {

    let input = document.getElementById('taskInput');
    let task = input.value.trim();

    if(task === "") {
        alert("Please enter a task!");
        return;
    }

    let li = document.createElement('li');
    let span = document.createElement('span');
    span.textContent = task;

    let button = document.createElement('button');
    button.textContent = "✓ Done";

    button.onclick = function() {
        li.remove();
        completed++;
        document.getElementById('taskCount').textContent =
        "Completed: " + completed;
    };

    li.appendChild(span);
    li.appendChild(button);

    document.getElementById('taskList').appendChild(li);

    input.value = "";
}


// QUIZ SYSTEM

const questions = [
{
    q: "Which language is used to structure a webpage?",
    options: ["CSS","HTML","Python","Java"],
    answer: "HTML"
},
{
    q: "Which language is used to style webpages?",
    options: ["HTML","C","CSS","SQL"],
    answer: "CSS"
},
{
    q: "What does CPU stand for?",
    options: ["Central Processing Unit",
    "Computer Personal Unit",
    "Central Program Utility",
    "Control Power Unit"],
    answer: "Central Processing Unit"
},
{
    q: "Which of these is an input device?",
    options: ["Monitor","Printer","Keyboard","Speaker"],
    answer: "Keyboard"
},
{
    q: "Which language is popular for web interactivity?",
    options: ["JavaScript","HTML","CSS","XML"],
    answer: "JavaScript"
}
];

let current = 0;
let points = 0;
let answered = false;

function loadQuestion() {

    answered = false;

    let q = questions[current];

    document.getElementById('question').textContent =
    (current+1) + ". " + q.q;

    document.getElementById('options').innerHTML = "";

    q.options.forEach(option => {

        let button = document.createElement('button');
        button.className = "option";
        button.textContent = option;

        button.onclick = function() {
            checkAnswer(option, button);
        };

        document.getElementById('options').appendChild(button);
    });

    document.getElementById('quizResult').textContent = "";
    document.getElementById('nextBtn').style.display = "none";
    document.getElementById('score').textContent = "";
}

function checkAnswer(selected, button) {

    if(answered) return;

    answered = true;

    if(selected === questions[current].answer) {
        points++;
        document.getElementById('quizResult').textContent =
        "🎉 Correct Answer!";
    } else {
        document.getElementById('quizResult').textContent =
        "❌ Correct answer: " + questions[current].answer;
    }

    document.getElementById('nextBtn').style.display = "inline-block";
}

function nextQuestion() {

    current++;

    if(current < questions.length) {
        loadQuestion();
    } else {
        document.getElementById('question').textContent =
        "🎊 Quiz Completed!";

        document.getElementById('options').innerHTML = "";

        document.getElementById('quizResult').textContent =
        "Your score: " + points + " / " + questions.length;

        document.getElementById('nextBtn').textContent = "Play Again";

        document.getElementById('nextBtn').onclick = function() {
            current = 0;
            points = 0;
            document.getElementById('nextBtn').textContent =
            "Next Question →";
            document.getElementById('nextBtn').onclick = nextQuestion;
            loadQuestion();
        };
    }
}

loadQuestion();


// CONTACT FORM

document.getElementById('contactForm').addEventListener('submit',
function(event) {

    event.preventDefault();

    let name = document.getElementById('name').value;

    document.getElementById('feedbackResult').textContent =
    "Thank you, " + name + "! Your feedback has been received.";

    this.reset();
});

</script>

</body>
</html>

