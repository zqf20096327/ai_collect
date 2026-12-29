<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/name.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/name-light.svg">
    <img src="assets/name.svg" width="100%" alt="Hi, I'm Omkar Solat">
  </picture>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&width=640&lines=AI%2FML+student+%C2%B7+B.Tech+CSE;Evaluating+ML+models%2C+not+just+training+them;Computer+vision+%C2%B7+Recommender+systems+%C2%B7+SLAM;21+merged+PRs+in+open+source" alt="Typing SVG">
</p>

<h3 align="center">Building ML systems you can measure, run and trust.</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/omkar-solat-os17"><img src="https://img.shields.io/badge/LinkedIn-Omkar%20Solat-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:omkarsolat2007@gmail.com"><img src="https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://omkarsolat-17.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-Live-181717?style=flat-square&logo=github&logoColor=white" alt="Portfolio"></a>
  <a href="https://leetcode.com/u/omkarsolat_17/"><img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode"></a>
</p>

<p align="center"><img src="assets/divider.svg" width="200" alt=""></p>

### About Me

I'm a **B.Tech CSE (AI/ML) student**. I build projects to learn model evaluation, computer vision and robotics software. For each one, I try to show the assumptions, limitations and run steps, not just the model.

- 🎬 **Recommendation systems:** an evaluation study of seven recommenders on MovieLens 100K, with leakage-aware splits and a frozen, single-shot test.
- 🤟 **Computer vision:** a sign-image classifier with webcam, video and image inference.
- 🤖 **Robotics:** I contributed to SLAM, localization and mapping in the [Trishul-UGV](https://github.com/OmkarSolat-17/Trishul-UGV) team project.

**Ask me about:** recommender evaluation, sign-language CV pipelines, or ROS 2 SLAM.

<p align="center"><img src="assets/divider.svg" width="200" alt=""></p>

### 🔭 Now

- **Training** the sign-language model on a public dataset ([Sign-Language-Recognition-System](https://github.com/OmkarSolat-17/Sign-Language-Recognition-System)).
- **Preparing** VaaNi, a voice-first maths and science tutor for visually impaired students, for a school pilot: real screen-reader testing (NVDA, TalkBack) and teacher review of all 21 lessons ([VaaNi](https://github.com/OmkarSolat-17/vaani-voice-learning-assistant)).

<p align="center"><img src="assets/divider.svg" width="200" alt=""></p>

### 📌 Focus

| Area | Evidence in my public repositories |
| :--- | :--- |
| **ML evaluation** | Offline study of seven recommenders on MovieLens 100K in [Movie-Recommendation-System](https://github.com/OmkarSolat-17/Movie-Recommendation-System). A popularity baseline beat the personalized models, and the repo reports that plainly. |
| **Computer vision** | Training and inference workflow in [Sign-Language-Recognition-System](https://github.com/OmkarSolat-17/Sign-Language-Recognition-System) |
| **Robotics** | SLAM, localization and mapping in the team-built [Trishul-UGV](https://github.com/OmkarSolat-17/Trishul-UGV) |
| **Applied AI** | Career-guidance prototype with a live app: [MargDarshak-AI](https://github.com/OmkarSolat-17/MargDarshak-AI) |

<p align="center"><img src="assets/divider.svg" width="200" alt=""></p>

### 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/OmkarSolat-17/Movie-Recommendation-System">🎬 Movie Recommendation System</a></h3>
      <p>An evaluation-first study of seven recommenders on MovieLens 100K.</p>
      <ul>
        <li><b>Key finding:</b> a popularity baseline (validation NDCG@10 0.073) beat every personalized model. Explicit MF was closest at 0.071.</li>
        <li>Leakage-aware per-user temporal splits, full-catalog candidates, a 72-fit tuning grid, and one frozen test evaluation.</li>
        <li>Documented limitations: single-epoch Explicit MF, weak SVD and Hybrid, offline metrics only.</li>
        <li>GitHub Actions CI on Python 3.11 and 3.12 with lint, format and tests.</li>
      </ul>
      <p><code>Python</code> <code>scikit-learn</code> <code>NumPy</code> <code>pandas</code> <code>pytest</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/OmkarSolat-17/Trishul-UGV">🤖 Trishul UGV: SLAM &amp; Localization</a></h3>
      <p><b>Team project (5 members).</b> I own the localization and mapping package for a 4WD skid-steer robot in a Gazebo city: range-sensor SLAM, no GPS.</p>
      <ul>
        <li>A depth camera is converted into a 360-beam laser scan (0.2–15 m, 60° FOV) and fed into SLAM Toolbox online async mapping, with wheel odometry.</li>
        <li>Clear frame ownership: SLAM Toolbox alone publishes <code>map → odom</code>, Gazebo's DiffDrive publishes <code>odom → base_link</code>, and robot_state_publisher publishes the camera frame.</li>
        <li>Experimental visual odometry (ORB features with IMU fusion), run in isolation so it can't conflict with the TF tree.</li>
      </ul>
      <p><code>ROS 2</code> <code>Gazebo</code> <code>SLAM Toolbox</code> <code>Nav2</code> <code>OpenCV</code> <code>ORB</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Logical-Sprinters/GVP-Guard">🤝 GVP-Guard: open-source contributions</a></h3>
      <p>Contributed to a team-built verification platform through <b>21 merged pull requests</b>.</p>
      <ul>
        <li>Examples: vehicle tracking, ANPR, responsive UI/UX and execution-plan documentation.</li>
        <li><a href="https://github.com/Logical-Sprinters/GVP-Guard/pulls?q=is%3Apr%20is%3Amerged%20author%3AOmkarSolat-17">Browse the merged PRs</a> for individual scope and review history.</li>
      </ul>
      <p><code>Open source</code> <code>Computer vision</code> <code>Web UI</code> <code>Documentation</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/OmkarSolat-17/MargDarshak-AI">🧭 MargDarshak AI</a></h3>
      <p>Career-guidance prototype for engineering students: recommendations, skill-gap analysis, adaptive assessments and learning roadmaps.</p>
      <ul>
        <li><a href="https://marg-darshak-ai.vercel.app/">Open the live app</a>.</li>
        <li>Includes screenshots, architecture notes and stated limitations.</li>
      </ul>
      <p><code>Next.js</code> <code>TypeScript</code> <code>Gemini API (optional)</code></p>
    </td>
  </tr>
</table>

<details>
<summary><b>📂 More Projects</b></summary>

| Project | Description / role | Tech |
| :--- | :--- | :--- |
| [Sign-Language Recognition](https://github.com/OmkarSolat-17/Sign-Language-Recognition-System) | TensorFlow/Keras single-sign classifier with MediaPipe hand detection. CI on Python 3.10–3.12. Training and results in progress. | Python, TensorFlow, MediaPipe, OpenCV |
| [VaaNi: Voice Learning Assistant](https://github.com/OmkarSolat-17/vaani-voice-learning-assistant) · [live app](https://vaani-voice-learning-assistant.vercel.app/) | **Team project.** Voice-first maths tutor for visually impaired students. | Web app, voice interaction, accessibility |
| [BrandGuard](https://github.com/OmkarSolat-17/BrandGuard) | **Team project: Database Designer.** Brand-governance workflow for marketing content, policy evidence and versioned human approvals. | FastAPI, PostgreSQL, Flutter/Dart |
| [Typing-Racing-Game](https://github.com/OmkarSolat-17/Typing-Racing-Game) | Browser typing racer with automated tests and CI. | React, TypeScript, Vitest |
| **CodeAlpha AI internship tasks:** [object detection](https://github.com/OmkarSolat-17/CodeAlpha_Object-Detection-and-Tracking), [FAQ chatbot](https://github.com/OmkarSolat-17/CodeAlpha_FAQs-Chatbot), [music generation](https://github.com/OmkarSolat-17/CodeAlpha_Music-Generation-with-AI) and [translation](https://github.com/OmkarSolat-17/CodeAlpha_Language-Translation-Tool). | Four task projects: detection and tracking, FAQ matching, MusicGen, and MyMemory translation. | Python, Flask, OpenCV, PyTorch/Transformers |

</details>

<p align="center"><img src="assets/divider.svg" width="200" alt=""></p>

### 🌍 Open-Source Contributions

**[GVP-Guard](https://github.com/Logical-Sprinters/GVP-Guard):** 21 merged pull requests.

Examples: [ByteTrack vehicle tracking (#11)](https://github.com/Logical-Sprinters/GVP-Guard/pull/11) · [ANPR pipeline (#12)](https://github.com/Logical-Sprinters/GVP-Guard/pull/12) · [responsive UI/UX redesign (#17)](https://github.com/Logical-Sprinters/GVP-Guard/pull/17) · [execution-plan docs (#23)](https://github.com/Logical-Sprinters/GVP-Guard/pull/23).

<p align="center"><img src="assets/divider.svg" width="200" alt=""></p>

### 🛠️ Core Stack

<p align="center">
  <a href="https://github.com/OmkarSolat-17/Movie-Recommendation-System"><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"></a>
  <a href="https://github.com/OmkarSolat-17/Movie-Recommendation-System"><img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"></a>
  <a href="https://github.com/OmkarSolat-17/Sign-Language-Recognition-System"><img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow"></a>
  <a href="https://github.com/OmkarSolat-17/Sign-Language-Recognition-System"><img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"></a>
  <a href="https://github.com/OmkarSolat-17/Sign-Language-Recognition-System"><img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square" alt="MediaPipe"></a>
  <a href="https://github.com/OmkarSolat-17/Movie-Recommendation-System"><img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest"></a>
  <a href="https://github.com/OmkarSolat-17/Trishul-UGV"><img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2"></a>
  <a href="https://github.com/OmkarSolat-17/Trishul-UGV"><img src="https://img.shields.io/badge/Gazebo-Harmonic-5B8C3E?style=flat-square" alt="Gazebo"></a>
  <a href="https://github.com/OmkarSolat-17/Trishul-UGV"><img src="https://img.shields.io/badge/Nav2-Lifecycle-2D77C1?style=flat-square" alt="Nav2"></a>
  <a href="https://github.com/OmkarSolat-17/Movie-Recommendation-System"><img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"></a>
</p>

<p align="center"><sub>Each badge links to an example repository that uses the tool.</sub></p>

<p align="center"><img src="assets/divider.svg" width="200" alt=""></p>

### 📈 GitHub Activity

<div align="center">
  <p align="center">
    <a href="https://github.com/OmkarSolat-17"><picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/stats-dark-indigo-compact.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/stats-light-indigo-compact.svg">
      <img height="165" src="./assets/stats-light-indigo-compact.svg" alt="Public GitHub statistics">
    </picture></a>&nbsp;&nbsp;
    <a href="https://github.com/OmkarSolat-17"><picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/streak-dark-indigo-compact.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/streak-light-indigo-compact.svg">
      <img height="165" src="./assets/streak-light-indigo-compact.svg" alt="GitHub contribution streak">
    </picture></a>
  </p>
  <p>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OmkarSolat-17/OmkarSolat-17/output/github-contribution-grid-snake-indigo-circuit-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/OmkarSolat-17/OmkarSolat-17/output/github-contribution-grid-snake-indigo-circuit.svg">
      <img alt="Contribution Snake" src="https://raw.githubusercontent.com/OmkarSolat-17/OmkarSolat-17/output/github-contribution-grid-snake-indigo-circuit-dark.svg">
    </picture>
  </p>
  <p><sub>Public GitHub stats and contribution activity.</sub></p>
</div>

<p align="center"><img src="assets/divider.svg" width="200" alt=""></p>

### 📬 Let's Connect

<p align="center">
  <a href="https://www.linkedin.com/in/omkar-solat-os17"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:omkarsolat2007@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20Hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://omkarsolat-17.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-Visit-181717?style=for-the-badge&logo=github&logoColor=white" alt="Portfolio"></a>
</p>

<p align="center"><img src="assets/divider.svg" width="200" alt=""></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/footer.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/footer-light.svg">
    <img src="assets/footer.svg" width="100%" alt="Built to be measured, run and improved. Open to internships and collaborators in ML, vision and robotics.">
  </picture>
</p>
