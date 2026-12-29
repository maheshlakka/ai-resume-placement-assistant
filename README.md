# ai-resume-placement-assistant
- Lines 11–537: CSS styles
- Lines 540–1154: the login screen and app pages (Dashboard, Resume, Job Roles, Skill Gap, Aptitude Round, Mock Interview, Results)
- From line 1155: JavaScript

**Good to know**

- The login accepts any email and password. It is not real security.
- The resume analysis and interview scoring use keyword and length rules in the browser, not an AI model.
- The four scores on the Dashboard are written into the HTML as sample values.

The code was compared with the live site: the live page has the same code plus a few lines that Netlify adds automatically. The app itself was not run in a browser.

## Full code: index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>AI Placement Assistant</title>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #f4f7fb;
            color: #222;
        }

        /* ---------- LOGIN ---------- */

        .login-page {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #667eea, #764ba2);
        }

        .login-box {
            background: white;
            width: 380px;
            padding: 35px;
            border-radius: 15px;
            box-shadow: 0 15px 40px rgba(0,0,0,0.2);
        }

        .login-box h1 {
            text-align: center;
            margin-bottom: 10px;
            color: #4f46e5;
        }

        .login-box p {
            text-align: center;
            color: #777;
            margin-bottom: 25px;
        }

        .input-group {
            margin-bottom: 18px;
        }

        .input-group label {
            display: block;
            margin-bottom: 7px;
            font-weight: bold;
        }

        .input-group input,
        .input-group select {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 15px;
        }

        .btn {
            width: 100%;
            padding: 13px;
            border: none;
            border-radius: 8px;
            background: #4f46e5;
            color: white;
            font-size: 16px;
            cursor: pointer;
        }

        .btn:hover {
            background: #3730a3;
        }

        /* ---------- MAIN APP ---------- */

        .app {
            display: none;
            min-height: 100vh;
        }

        .sidebar {
            position: fixed;
            left: 0;
            top: 0;
            width: 240px;
            height: 100vh;
            background: #111827;
            color: white;
            padding: 25px 15px;
        }

        .sidebar h2 {
            text-align: center;
            margin-bottom: 35px;
        }

        .sidebar button {
            width: 100%;
            padding: 13px;
            margin-bottom: 10px;
            border: none;
            border-radius: 8px;
            background: transparent;
            color: white;
            text-align: left;
            cursor: pointer;
            font-size: 15px;
        }

        .sidebar button:hover {
            background: #374151;
        }

        .sidebar button.active-nav {
            background: #4f46e5;
        }

        .sidebar button:disabled {
            opacity: 0.35;
            cursor: not-allowed;
        }

        .sidebar button:disabled:hover {
            background: transparent;
        }

        .unlock-msg {
            margin-top: 15px;
            padding: 14px;
            background: #dcfce7;
            color: #166534;
            border-radius: 8px;
            font-weight: bold;
            text-align: center;
        }

        .logout {
            margin-top: 30px;
            background: #dc2626 !important;
        }

        .main {
            margin-left: 240px;
            padding: 30px;
        }

        .page {
            display: none;
        }

        .page.active {
            display: block;
        }

        .header {
            margin-bottom: 25px;
        }

        .header h1 {
            font-size: 30px;
            margin-bottom: 5px;
        }

        .header p {
            color: #666;
        }

        /* ---------- DASHBOARD ---------- */

        .cards {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 20px;
            margin-bottom: 30px;
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.06);
        }

        .card h3 {
            color: #777;
            font-size: 14px;
            margin-bottom: 10px;
        }

        .card .number {
            font-size: 30px;
            font-weight: bold;
            color: #4f46e5;
        }

        .dashboard-box {
            background: white;
            padding: 25px;
            border-radius: 12px;
            margin-bottom: 20px;
        }

        /* ---------- UPLOAD ---------- */

        .upload-box {
            background: white;
            padding: 40px;
            border-radius: 12px;
            text-align: center;
            border: 2px dashed #aaa;
            margin-bottom: 20px;
        }

        .upload-box input {
            margin: 20px;
        }

        .file-name {
            margin-top: 10px;
            color: #16a34a;
            font-weight: bold;
        }

        /* ---------- JOB ---------- */

        .job-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
        }

        .job-card {
            background: white;
            padding: 25px;
            border-radius: 12px;
            cursor: pointer;
            border: 2px solid transparent;
            transition: 0.2s;
        }

        .job-card:hover {
            border-color: #4f46e5;
            transform: translateY(-3px);
        }

        .job-card h3 {
            margin-bottom: 10px;
        }

        .job-card p {
            color: #666;
            margin-bottom: 10px;
        }

        .skills span {
            display: inline-block;
            background: #eef2ff;
            color: #4338ca;
            padding: 5px 8px;
            margin: 3px;
            border-radius: 5px;
            font-size: 12px;
        }

        /* ---------- SKILL GAP ---------- */

        .skill-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
        }

        .skill-box {
            background: white;
            padding: 25px;
            border-radius: 12px;
        }

        .skill-box h2 {
            margin-bottom: 20px;
        }

        .skill-item {
            display: flex;
            justify-content: space-between;
            padding: 12px;
            margin-bottom: 8px;
            border-radius: 7px;
        }

        .available {
            background: #dcfce7;
            color: #166534;
        }

        .missing {
            background: #fee2e2;
            color: #991b1b;
        }

        .match-score {
            text-align: center;
            margin: 25px 0;
        }

        .score-circle {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            background: #eef2ff;
            border: 12px solid #4f46e5;
            display: flex;
            justify-content: center;
            align-items: center;
            margin: auto;
            font-size: 32px;
            font-weight: bold;
            color: #4f46e5;
        }

        /* ---------- INTERVIEW ---------- */

        .interview-box {
            background: white;
            padding: 30px;
            border-radius: 12px;
            max-width: 800px;
        }

        .question-number {
            color: #4f46e5;
            font-weight: bold;
            margin-bottom: 15px;
        }

        .question {
            font-size: 22px;
            margin-bottom: 25px;
        }

        textarea {
            width: 100%;
            min-height: 150px;
            padding: 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            resize: vertical;
            font-size: 15px;
            margin-bottom: 15px;
        }

        /* ---------- APTITUDE ROUND ---------- */

        .aptitude-box {
            background: white;
            padding: 30px;
            border-radius: 12px;
            max-width: 800px;
        }

        .option-btn {
            display: block;
            width: 100%;
            text-align: left;
            padding: 14px 16px;
            margin-bottom: 10px;
            border: 2px solid #ddd;
            border-radius: 8px;
            background: white;
            font-size: 15px;
            cursor: pointer;
            transition: 0.15s;
        }

        .option-btn:hover:not(:disabled) {
            border-color: #4f46e5;
            background: #f5f6ff;
        }

        .option-btn.selected {
            border-color: #4f46e5;
            background: #eef2ff;
        }

        .option-btn.correct {
            border-color: #16a34a;
            background: #dcfce7;
            color: #166534;
            font-weight: bold;
        }

        .option-btn.incorrect {
            border-color: #dc2626;
            background: #fee2e2;
            color: #991b1b;
            font-weight: bold;
        }

        .option-btn:disabled {
            cursor: default;
        }

        .aptitude-score-banner {
            text-align: center;
            margin-bottom: 20px;
        }

        /* ---------- BREAKDOWN TABLES ---------- */

        .breakdown-item {
            border: 1px solid #eee;
            border-radius: 10px;
            padding: 16px;
            margin-bottom: 14px;
        }

        .breakdown-item .b-question {
            font-weight: bold;
            margin-bottom: 8px;
        }

        .breakdown-item .b-answer {
            color: #444;
            margin-bottom: 8px;
            font-size: 14px;
        }

        .breakdown-item .b-score {
            display: inline-block;
            padding: 3px 10px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: bold;
            margin-bottom: 8px;
        }

        .b-score.high {
            background: #dcfce7;
            color: #166534;
        }

        .b-score.mid {
            background: #fef9c3;
            color: #854d0e;
        }

        .b-score.low {
            background: #fee2e2;
            color: #991b1b;
        }

        .breakdown-item .b-drawback {
            color: #991b1b;
            font-size: 14px;
        }

        /* ---------- RESULTS ---------- */

        .result-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 20px;
            margin-bottom: 25px;
        }

        .result-card {
            background: white;
            padding: 25px;
            border-radius: 12px;
            text-align: center;
        }

        .result-card h2 {
            font-size: 35px;
            color: #4f46e5;
            margin: 10px;
        }

        .feedback {
            background: white;
            padding: 25px;
            border-radius: 12px;
        }

        .feedback li {
            margin: 12px 0;
            list-style-position: inside;
        }

        /* ---------- RESPONSIVE ---------- */

        @media(max-width: 900px) {

            .cards,
            .job-grid,
            .result-grid {
                grid-template-columns: 1fr 1fr;
            }

            .skill-container {
                grid-template-columns: 1fr;
            }
        }

        @media(max-width: 650px) {

            .sidebar {
                width: 100%;
                height: auto;
                position: relative;
            }

            .main {
                margin-left: 0;
            }

            .cards,
            .job-grid,
            .result-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>

<body>


<!-- =====================================================
                    LOGIN PAGE
===================================================== -->

<div class="login-page" id="loginPage">

    <div class="login-box">

        <h1>AI Placement Assistant</h1>

        <p>Your Personal AI Career Companion</p>

        <div class="input-group">
            <label>Email</label>
            <input type="email" id="email"
                   placeholder="Enter your email"
                   onkeydown="handleLoginKey(event)">
        </div>

        <div class="input-group">
            <label>Password</label>
            <input type="password" id="password"
                   placeholder="Enter your password"
                   onkeydown="handleLoginKey(event)">
        </div>

        <button class="btn" onclick="login()">
            Login
        </button>

    </div>

</div>


<!-- =====================================================
                    MAIN APPLICATION
===================================================== -->

<div class="app" id="app">


    <!-- SIDEBAR -->

    <div class="sidebar">

        <h2>AI Assistant</h2>

        <button data-page="dashboard" onclick="showPage('dashboard')" disabled>
            🏠 Dashboard
        </button>

        <button data-page="resume" onclick="showPage('resume')">
            📄 Resume
        </button>

        <button data-page="jobs" onclick="showPage('jobs')" disabled>
            🎯 Job Roles
        </button>

        <button data-page="skills" onclick="showPage('skills')" disabled>
            🧠 Skill Gap
        </button>

        <button data-page="aptitude" onclick="showPage('aptitude')" disabled>
            🧩 Aptitude Round
        </button>

        <button data-page="interview" onclick="showPage('interview')" disabled>
            🎤 Mock Interview
        </button>

        <button data-page="results" onclick="showPage('results')" disabled>
            📊 Results
        </button>

        <button class="logout" onclick="logout()">
            🚪 Logout
        </button>

    </div>


    <!-- MAIN CONTENT -->

    <div class="main">


        <!-- =================================================
                        DASHBOARD
        ================================================== -->

        <section class="page active" id="dashboard">

            <div class="header">

                <h1>Welcome to your Dashboard 👋</h1>

                <p>
                    Track your placement preparation progress.
                </p>

            </div>


            <div class="cards">

                <div class="card">
                    <h3>Resume Score</h3>
                    <div class="number">76%</div>
                </div>

                <div class="card">
                    <h3>Job Match</h3>
                    <div class="number">72%</div>
                </div>

                <div class="card">
                    <h3>Interview Score</h3>
                    <div class="number">68%</div>
                </div>

                <div class="card">
                    <h3>Readiness</h3>
                    <div class="number">71%</div>
                </div>

            </div>


            <div class="dashboard-box">

                <h2>🎯 Current Target</h2>

                <br>

                <p>
                    <strong>Branch:</strong>
                    <span id="dashboardBranch">Computer Science / IT</span>
                </p>

                <br>

                <p>
                    <strong>Job Role:</strong>
                    <span id="dashboardJobRole">Java Developer</span>
                </p>

                <br>

                <p>
                    <strong>Skills to improve:</strong>
                    Spring Boot, REST API, Git
                </p>

            </div>


            <div class="dashboard-box">

                <h2>🗺️ Preparation Progress</h2>

                <br>

                <p>
                    Your placement preparation is
                    <strong>71%</strong> complete.
                </p>

            </div>

        </section>


        <!-- =================================================
                        RESUME
        ================================================== -->

        <section class="page" id="resume">

            <div class="header">

                <h1>Resume Analyzer 📄</h1>

                <p>
                    Upload your resume for analysis.
                </p>

            </div>


            <div class="upload-box">

                <h2>Upload Your Resume</h2>

                <p>
                    Supported format: PDF
                </p>

                <div class="input-group" style="max-width:360px; margin:20px auto; text-align:left;">

                    <label>Your Branch / Department</label>

                    <select id="branchSelect">

                        <option value="cse">Computer Science / IT</option>
                        <option value="ece">Electronics &amp; Communication (ECE)</option>
                        <option value="eee">Electrical &amp; Electronics (EEE)</option>
                        <option value="mechanical">Mechanical Engineering (MEC)</option>
                        <option value="food">Food Technology</option>
                        <option value="hotel">Hotel Management</option>

                    </select>

                </div>

                <input
                    type="file"
                    id="resumeFile"
                    accept=".pdf"
                    onchange="showFileName()"
                >

                <div
                    class="file-name"
                    id="fileName">
                </div>

                <br>

                <button
                    class="btn"
                    onclick="analyzeResume()">

                    Analyze Resume

                </button>

            </div>


            <div
                class="dashboard-box"
                id="resumeResult"
                style="display:none;">

                <h2>Resume Analysis</h2>

                <br>

                <p>Resume Score: <strong id="resumeResultScore">76/100</strong></p>

                <p>Detected Branch: <strong id="resumeResultBranch">Computer Science / IT</strong></p>

                <p id="resumeDetectionNote" style="color:#666; font-size:13px; margin-top:4px;"></p>

                <br>

                <div id="resumeResultBullets"></div>

            </div>

            <div class="unlock-msg" id="unlockMsg" style="display:none;">
                ✅ Resume analyzed! The rest of the sidebar is now unlocked — explore Job Roles, Skill Gap, Aptitude Round, Mock Interview and Results.
            </div>

        </section>


        <!-- =================================================
                        JOB ROLES
        ================================================== -->

        <section class="page" id="jobs">

            <div class="header">

                <h1>Select Target Job 🎯</h1>

                <p>
                    Choose the role you want to prepare for.
                </p>

                <p id="jobsBranchLabel" style="color:#4f46e5; font-weight:bold; margin-top:5px;"></p>

            </div>


            <div class="job-grid" id="jobGrid">
                <!-- Job cards are rendered dynamically based on the
                     branch detected/selected on the Resume page. -->
            </div>

        </section>


        <!-- =================================================
                        SKILL GAP
        ================================================== -->

        <section class="page" id="skills">

            <div class="header">

                <h1>Skill Gap Analysis 🧠</h1>

                <p>
                    Compare your skills with the selected job role.
                </p>

            </div>


            <div class="match-score">

                <div class="score-circle" id="skillMatchCircle">
                    72%
                </div>

                <br>

                <h2>Job Match Score</h2>

                <p>
                    Target Role:
                    <strong id="selectedJob">
                        Java Developer
                    </strong>
                </p>

            </div>


            <div class="skill-container">


                <div class="skill-box">

                    <h2>✅ Your Skills</h2>

                    <div id="yourSkillsList"></div>

                </div>


                <div class="skill-box">

                    <h2>❌ Missing Skills</h2>

                    <div id="missingSkillsList"></div>

                </div>

            </div>

        </section>


        <!-- =================================================
                        APTITUDE ROUND
        ================================================== -->

        <section class="page" id="aptitude">

            <div class="header">

                <h1>Aptitude Round 🧩</h1>

                <p>
                    Quick logical and quantitative reasoning game.
                </p>

                <p id="aptBranchLabel" style="color:#4f46e5; font-weight:bold; margin-top:5px;"></p>

            </div>


            <div class="aptitude-box" id="aptitudeQuizBox">

                <div
                    class="question-number"
                    id="aptQuestionNumber">

                    Question 1 of 8

                </div>

                <div
                    class="question"
                    id="aptQuestion">
                </div>

                <div id="aptOptions"></div>

                <button
                    class="btn"
                    id="aptNextBtn"
                    onclick="nextAptitudeQuestion()"
                    disabled>

                    Next Question

                </button>

            </div>


            <div
                class="aptitude-box"
                id="aptitudeResultsBox"
                style="display:none;">

                <div class="aptitude-score-banner">

                    <div class="score-circle" id="aptScoreCircle">
                        0/8
                    </div>

                    <br>

                    <h2>Aptitude Score</h2>

                </div>

                <div id="aptBreakdownList"></div>

                <button class="btn" onclick="startAptitudeRound()">
                    🔄 Retake Aptitude Round
                </button>

            </div>

        </section>


        <!-- =================================================
                        INTERVIEW
        ================================================== -->

        <section class="page" id="interview">

            <div class="header">

                <h1>AI Mock Interview 🎤</h1>

                <p>
                    Test your technical and communication skills.
                </p>

                <p id="interviewBranchLabel" style="color:#4f46e5; font-weight:bold; margin-top:5px;"></p>

            </div>


            <div class="interview-box">

                <div
                    class="question-number"
                    id="questionNumber">

                    Question 1 of 5

                </div>


                <div
                    class="question"
                    id="question">

                    Tell me about yourself.

                </div>


                <textarea
                    id="answer"
                    placeholder="Type your answer here..."></textarea>


                <button
                    class="btn"
                    onclick="nextQuestion()">

                    Submit Answer

                </button>

            </div>

        </section>


        <!-- =================================================
                        RESULTS
        ================================================== -->

        <section class="page" id="results">

            <div class="header">

                <
