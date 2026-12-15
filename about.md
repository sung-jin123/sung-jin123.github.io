---
layout: default
title: About
permalink: /about/
---

<div class="hero-section" style="padding: 100px 0; background: var(--background-color); border-bottom: 1px solid var(--border-color); text-align: center;">
    <div class="container">
        <h1 style="font-size: var(--font-size-3xl); letter-spacing: -0.02em; color: var(--text-primary);">SungJin Han (한성진)</h1>
        <p style="color: var(--text-secondary); opacity: 0.7; max-width: 600px; margin: 0 auto; font-weight: 300;">M.S. Student in Intelligent Robotics · Sungkyunkwan University<br>
        sungjinhan@g.skku.edu</p>
    </div>
</div>

<div class="about-content">
    <div class="container">

        <section class="about-section">
            <h2>About Me</h2>
            <p>I am an M.S. student at the Robotics Innovatory Lab, Sungkyunkwan University. My research connects bendable capacitive proximity sensors to real-time reactive robot control for safe Human–Robot Interaction. I work across sensor design and fabrication, embedded signal processing, capacitive–ToF distance fusion, and RMPflow-based reactive avoidance.</p>
            <p>I received my B.S. in Mechanical System Engineering from Hansung University (2023), where my capstone project combined YOLOv4 object detection, inverse kinematics, and a 4-DOF robot arm for automated shelf restocking.</p>
        </section>

        <section class="about-section">
            <h2>Research Interests</h2>
            <div class="features-list">
                <div class="feature-item">
                    <h3><i class="fas fa-robot"></i> Reactive Motion Control</h3>
                    <p>Real-time adaptive control frameworks for safe robot operation in dynamic environments.</p>
                </div>

                <div class="feature-item">
                    <h3><i class="fas fa-hands"></i> Robotic Sensor Fusion for HRI</h3>
                    <p>Sensor fusion approaches enabling safe and intuitive Human-Robot Interaction.</p>
                </div>

                <div class="feature-item">
                    <h3><i class="fas fa-microchip"></i> Proximity Sensor Based Robot Control</h3>
                    <p>Bendable capacitive proximity sensors for detecting and responding to nearby objects and humans.</p>
                </div>

                <div class="feature-item">
                    <h3><i class="fas fa-broadcast-tower"></i> Proximity Sensor Utilizing Field Sensing</h3>
                    <p>Electric field-based proximity sensing for non-contact detection in robotics applications.</p>
                </div>
            </div>
        </section>

        <section class="about-section">
            <h2>Education</h2>
            <div class="features-list">
                <div class="feature-item">
                    <h3><i class="fas fa-graduation-cap"></i> M.S. in Intelligent Robotics</h3>
                    <p><strong>Sungkyunkwan University</strong> · Sep. 2024 – Present · Suwon, Korea</p>
                </div>
                <div class="feature-item">
                    <h3><i class="fas fa-university"></i> B.S. in Mechanical System Engineering</h3>
                    <p><strong>Hansung University</strong> · Mar. 2017 – Aug. 2023 · Seoul, Korea<br>
                    Thesis: <em>Automated logistics organization in unmanned convenience stores Design and build a deep learning-based 4DOF robot arm</em></p>
                </div>
            </div>
        </section>

        <section class="about-section">
<h2>Master’s Research</h2>
<p><em>Safe Reactive Control for Human-Robot Interaction Using Bendable Capacitive Proximity Sensor</em> (2026).</p>
<p>I developed a bendable proximity sensing system and connected its distance estimates to real-robot safety behaviors. Validation includes AMR emergency stopping and UR10 reactive avoidance with static obstacles, human approach, and a pick-and-place task.</p>
<p><a href="{{ '/projects/rmpflow-safe-reactive-motion/' | relative_url }}">Explore the proximity-based reactive avoidance research →</a></p>
</section>
<section class="about-section" id="publications">
<h2>Publications</h2>
{% include publications.html %}
</section>

        <section class="about-section">
            <h2>Patents</h2>
            <div class="getting-started-steps">
                <ol>
                    <li>[출원] 임홍식, 강현창, <strong>한성진</strong>, 이현용, 이윤행, "벤더블 센서 플랫폼", KR-Application No. 10-2024-0202353</li>
                </ol>
            </div>
        </section>

        <section class="about-section">
        <h2>Research Projects</h2>
        <div class="features-list">
            <div class="feature-item">
                <h3><i class="fas fa-industry"></i> 산학협력 프로젝트 · Sep. 2024 – Present</h3>
                <p><strong>에이딘로보틱스 (Aidin Robotics)</strong> · Korea<br><br>
                실시간 충돌상황 감지 및 회피 지능이 탑재된 로봇충돌 안전용 SoC 통합플랫폼 개발<br><br>
                Development of proximity sensor module for Human-Robot Interaction</p>
            </div>
        </div>
        </section>

        <section class="about-section">
            <h2>Awards</h2>
            <div class="perfect-for-grid">
                <div class="perfect-for-item">
                    <h4>한성대학교 총장상 (공로상)</h4>
                    <p>Hansung University · Aug. 2023</p>
                </div>
                <div class="perfect-for-item">
                    <h4>한성 학술소모임 지원프로그램</h4>
                    <p>Excellence Award · Bladeless Drone Project<br>Hansung University · Dec. 2022</p>
                </div>
            </div>
        </section>



        <section class="about-section">
            <h2>Skills</h2>
            <div class="tech-stack">
                <div class="tech-item"><i class="fas fa-drafting-compass"></i><span>Inventor</span></div>
                <div class="tech-item"><i class="fas fa-drafting-compass"></i><span>UG NX</span></div>
                <div class="tech-item"><i class="fas fa-microchip"></i><span>Altium</span></div>
                <div class="tech-item"><i class="fas fa-code"></i><span>STM32CubeIDE</span></div>
                <div class="tech-item"><i class="fas fa-robot"></i><span>ROS1, ROS2</span></div>
                <div class="tech-item"><i class="fab fa-python"></i><span>Python</span></div>
                <div class="tech-item"><i class="fas fa-code"></i><span>C / C++</span></div>
                <div class="tech-item"><i class="fas fa-calculator"></i><span>MATLAB</span></div>
                <div class="tech-item"><i class="fas fa-wave-square"></i><span>LabVIEW</span></div>
            </div>
        </section>

    </div>
</div>

<style>
.about-content {
    padding: var(--spacing-2xl) 0;
}

.about-section {
    margin-bottom: var(--spacing-3xl);
}

.about-section h2 {
    color: var(--text-primary);
    margin-bottom: var(--spacing-lg);
    padding-bottom: var(--spacing-sm);
    border-bottom: 1px solid var(--border-color);
    font-size: var(--font-size-2xl);
    letter-spacing: -0.01em;
}

.features-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: var(--spacing-xl);
    margin-top: var(--spacing-lg);
}

.feature-item {
    padding: var(--spacing-lg);
    background-color: var(--surface-color);
    border-radius: var(--radius-sm);
    border: none;
    box-shadow: 0 4px 20px var(--shadow-color);
    transition: transform var(--transition-normal), box-shadow var(--transition-normal);
}

.feature-item:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 30px var(--shadow-hover);
}

.feature-item h3 {
    display: flex;
    align-items: center;
    gap: var(--spacing-sm);
    color: var(--text-primary);
    margin-bottom: var(--spacing-md);
}

.feature-item h3 i {
    color: var(--primary-color);
    font-size: var(--font-size-lg);
}

.perfect-for-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: var(--spacing-lg);
    margin-top: var(--spacing-lg);
}

.perfect-for-item {
    text-align: center;
    padding: var(--spacing-lg);
    background-color: var(--surface-color);
    border-radius: var(--radius-lg);
    border: 1px solid var(--border-color);
}

.perfect-for-item h4 {
    color: var(--primary-color);
    margin-bottom: var(--spacing-sm);
}

.tech-stack {
    display: flex;
    flex-wrap: wrap;
    gap: var(--spacing-lg);
    justify-content: center;
    margin-top: var(--spacing-lg);
}

.tech-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: var(--spacing-sm);
    padding: var(--spacing-lg);
    background-color: var(--surface-color);
    border-radius: var(--radius-lg);
    border: 1px solid var(--border-color);
    min-width: 120px;
}

.tech-item i {
    font-size: var(--font-size-2xl);
    color: var(--accent-color);
}

.tech-item span {
    font-weight: var(--font-weight-medium);
    color: var(--text-primary);
}

.getting-started-steps {
    background-color: var(--surface-color);
    padding: var(--spacing-xl);
    border-radius: var(--radius-lg);
    border: 1px solid var(--border-color);
    margin: var(--spacing-lg) 0;
}

.getting-started-steps li {
    margin-bottom: var(--spacing-md);
    line-height: var(--line-height-relaxed);
}

.cta-buttons {
    display: flex;
    gap: var(--spacing-md);
    justify-content: center;
    flex-wrap: wrap;
    margin-top: var(--spacing-xl);
}

@media (max-width: 640px) {
    .features-list {
        grid-template-columns: 1fr;
    }

    .perfect-for-grid {
        grid-template-columns: 1fr;
    }

    .tech-stack {
        justify-content: center;
    }

    .cta-buttons {
        flex-direction: column;
        align-items: center;
    }
}
</style>
