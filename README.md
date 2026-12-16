const session = localStorage.getItem("qw_session");

if (!session) {
    window.location.href = "home.html";
} else {
    document.getElementById("welcomeMessage").textContent =
        "Welcome, " + session + "!";
}


function showSection(section) {
    document.getElementById("dashboard").style.display = "none";

    document.querySelectorAll(".section").forEach(item => {
        item.style.display = "none";
    });

    document.getElementById(section).style.display = "block";

    if (section === "scores") {
        loadScores();
    }

    if (section === "answer") {
        backToCodeEntry();
    }
}


function showHome() {
    document.getElementById("dashboard").style.display = "block";

    document.querySelectorAll(".section").forEach(item => {
        item.style.display = "none";
    });

    currentQuiz = null;
}


function logout() {
    localStorage.removeItem("qw_session");
    window.location.href = "home.html";
}


let questionCount = 0;

function addQuestion() {
    questionCount++;

    const box = document.createElement("div");
    box.className = "question-box";

    box.innerHTML = `
        <h3>Question ${questionCount}</h3>

        <input class="question" placeholder="Enter question">

        <input class="choice" placeholder="Choice A">
        <input class="choice" placeholder="Choice B">
        <input class="choice" placeholder="Choice C">
        <input class="choice" placeholder="Choice D">

        <label>Correct Answer</label>

        <select class="correct">
            <option value="">Select answer</option>
            <option value="0">Choice A</option>
            <option value="1">Choice B</option>
            <option value="2">Choice C</option>
            <option value="3">Choice D</option>
        </select>

        <button type="button" onclick="removeQuestion(this)">
            REMOVE
        </button>
    `;

    document.getElementById("questions").appendChild(box);
}


function removeQuestion(button) {
    button.parentElement.remove();

    const boxes = document.querySelectorAll(
        "#questions .question-box"
    );

    questionCount = boxes.length;

    boxes.forEach((box, index) => {
        box.querySelector("h3").textContent =
            "Question " + (index + 1);
    });
}


function generateQuizCode() {
    const quizzes = JSON.parse(
        localStorage.getItem("qw_quizzes")
    ) || [];

    let code;

    do {
        code = Math.floor(
            100000 + Math.random() * 900000
        ).toString();

    } while (quizzes.some(quiz => quiz.code === code));

    return code;
}


function saveQuiz() {
    const title = document.getElementById("quizTitle")
        .value.trim();

    const boxes = document.querySelectorAll(
        "#questions .question-box"
    );

    if (!title || boxes.length === 0) {
        alert("Enter a quiz title and add at least one question!");
        return;
    }

    const questions = [];

    for (const box of boxes) {
        const question = box.querySelector(".question")
            .value.trim();

        const choices = Array.from(
            box.querySelectorAll(".choice")
        ).map(input => input.value.trim());

        const correct = box.querySelector(".correct").value;

        if (
            !question ||
            choices.some(choice => !choice) ||
            correct === ""
        ) {
            alert("Please complete all questions and choices!");
            return;
        }

        questions.push({
            question: question,
            choices: choices,
            correct: Number(correct)
        });
    }

    const quizzes = JSON.parse(
        localStorage.getItem("qw_quizzes")
    ) || [];

    const quizCode = generateQuizCode();

    const newQuiz = {
        id: Date.now().toString(),
        code: quizCode,
        title: title,
        creator: session,
        questions: questions
    };

    quizzes.push(newQuiz);

    localStorage.setItem(
        "qw_quizzes",
        JSON.stringify(quizzes)
    );

    
    document.getElementById("createdQuizCode")
        .textContent = quizCode;

    document.getElementById("createdCodeBox")
        .style.display = "block";

    alert("Quiz saved successfully! Your quiz code is " + quizCode);


    document.getElementById("quizTitle").value = "";
    document.getElementById("questions").innerHTML = "";

    questionCount = 0;
    addQuestion();
}


function copyQuizCode() {
    const code = document.getElementById("createdQuizCode")
        .textContent;

    if (!code) {
        alert("No quiz code available.");
        return;
    }

    if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(code)
            .then(() => {
                alert("Quiz code copied!");
            })
            .catch(() => {
                alert("Please copy your quiz code manually: " + code);
            });
    } else {
        alert("Please copy your quiz code: " + code);
    }
}


let currentQuiz = null;

function findQuizByCode() {
    const code = document.getElementById("enterQuizCode")
        .value.trim();

    const message = document.getElementById("quizCodeMessage");

    if (!/^\d{6}$/.test(code)) {
        message.textContent = "Please enter a valid 6-digit quiz code.";
        return;
    }

    const quizzes = JSON.parse(
        localStorage.getItem("qw_quizzes")
    ) || [];

    const quiz = quizzes.find(item => item.code === code);

    if (!quiz) {
        message.textContent = "Invalid quiz code. Please try again.";
        return;
    }

    message.textContent = "";
    startQuiz(quiz.id);
}


function startQuiz(id) {
    const quizzes = JSON.parse(
        localStorage.getItem("qw_quizzes")
    ) || [];

    currentQuiz = quizzes.find(quiz => quiz.id === id);

    if (!currentQuiz) {
        alert("Quiz not found.");
        return;
    }

    document.getElementById("codeEntryArea").style.display = "none";
    document.getElementById("takeQuiz").style.display = "block";

    document.getElementById("answerTitle").textContent =
        currentQuiz.title;

    const area = document.getElementById("answerQuestions");
    area.innerHTML = "";

    currentQuiz.questions.forEach((item, index) => {
        const box = document.createElement("div");
        box.className = "question-box";

        const heading = document.createElement("h3");
        heading.textContent =
            (index + 1) + ". " + item.question;

        box.appendChild(heading);

        item.choices.forEach((choice, i) => {
            const label = document.createElement("label");
            const radio = document.createElement("input");

            radio.type = "radio";
            radio.name = "question" + index;
            radio.value = i;
            radio.required = true;

            label.append(radio, " " + choice);
            box.appendChild(label);
        });

        area.appendChild(box);
    });
}


function backToCodeEntry() {
    currentQuiz = null;

    document.getElementById("takeQuiz").style.display = "none";
    document.getElementById("codeEntryArea").style.display = "block";

    document.getElementById("quizCodeMessage").textContent = "";
    document.getElementById("enterQuizCode").value = "";
    document.getElementById("answerQuestions").innerHTML = "";
}

document.getElementById("answerForm").addEventListener(
    "submit",
    function(event) {
        event.preventDefault();

        if (!currentQuiz) {
            alert("Please join a quiz first.");
            return;
        }

        let score = 0;

        currentQuiz.questions.forEach((item, index) => {
            const selected = this.querySelector(
                'input[name="question' + index + '"]:checked'
            );

            if (
                selected &&
                Number(selected.value) === Number(item.correct)
            ) {
                score++;
            }
        });

        let scores = JSON.parse(
            localStorage.getItem("qw_scores")
        ) || [];

        
        scores = scores.filter(item =>
            !(item.username === session &&
              item.quizId === currentQuiz.id)
        );

    
        scores.push({
            username: session,
            quizId: currentQuiz.id,
            quizTitle: currentQuiz.title,
            score: score,
            total: currentQuiz.questions.length,
            date: new Date().toLocaleDateString()
        });

        localStorage.setItem(
            "qw_scores",
            JSON.stringify(scores)
        );

        alert(
            "Your score: " +
            score + "/" + currentQuiz.questions.length
        );

        currentQuiz = null;
        showSection("scores");
    }
);

function loadScores() {
    const scores = JSON.parse(
        localStorage.getItem("qw_scores")
    ) || [];

    const list = document.getElementById("scoreList");
    list.innerHTML = "";

    const myScores = scores.filter(item =>
        item.username === session
    );

    if (myScores.length === 0) {
        list.textContent =
            "You haven't answered any quizzes yet.";
        return;
    }

    const latestScore = myScores[myScores.length - 1];

    const card = document.createElement("div");
    card.className = "score-card";

    const heading = document.createElement("h2");
    heading.textContent = "My Latest Score";

    const result = document.createElement("h1");
    result.textContent =
        Number(latestScore.score) + " / " +
        Number(latestScore.total);

    const title = document.createElement("p");
    title.textContent = "Quiz: " + latestScore.quizTitle;

    const date = document.createElement("p");
    date.textContent = "Date: " + latestScore.date;

    card.append(heading, result, title, date);
    list.appendChild(card);
}


addQuestion();
