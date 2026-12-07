---
layout: archive
title: "Students"
permalink: /students/
author_profile: true
hide_title: true

student_groups:
  - title: "Graduate Students at UCF"
    students:
      - name: Jingzhou Ye
        initials: JY
        website: https://yjz2001.github.io/
        photo: /images/students/jingzhou.png
        type: PhD in CS
        period: Fall 2023 – Present
        honors: 2025 FCI Student Fellowship; 2026 IEEE S&P Student Travel Grant; CHI 2025 Best Paper Award

      - name: Zhaojie Hu
        initials: ZH
        website: https://yorca.github.io/
        photo: /images/students/zhaojie.jpg
        type: PhD in CS
        period: Fall 2023 – Present
        honors: ORCGS Doctoral Fellowship

      - name: Taiwo Olabamipe
        initials: TO
        website: https://github.com/olabamipetaiwo
        photo: /images/students/taiwo.jpg
        type: PhD in CS
        period: Fall 2025 – Present

      - name: Jihwan Song
        initials: JS
        photo:
        type: PhD in CS
        period: Fall 2025 – Present

      - name: Alexander Charkiewicz
        initials: AC
        photo:
        type: MS in CS
        period: Spring 2025 – Summer 2026

      - name: Sumanth Reddy Gutha
        initials: SG
        photo:
        type: MS in CS
        period: Spring 2026

      - name: Arianna Loucks
        initials: AL
        photo:
        type: MS in Cyber, SFS Student
        period: Summer 2025

      - name: Martin de Salterain
        initials: MS
        photo:
        type: CS Undergraduate to MS
        period: Spring 2024 – Spring 2026
        honors: Co-advised with Dr. Paul Gazzillo

      - name: Nilakshi Dashpute
        initials: ND
        photo:
        type: Graduate Student Hourly
        period: Fall 2026 – Present

      - name: Zachary Kertesz
        initials: ZK
        photo:
        type: Graduate Student Hourly
        period: Fall 2026 – Present

  - title: "Student Research Collaborators and Mentees"
    students:
      - name: Sungbin Park
        initials: SP
        photo:
        type: PhD Student, Hanyang University
        period: Fall 2022 – Present

      - name: Yifan Zhang
        initials: YZ
        website: https://1phan.com/
        photo:
        type: PhD Student, Indiana University Bloomington
        period: Fall 2021 – Spring 2024
        honors: Joined SDSU as a tenure-track assistant professor

      - name: Tao Jing
        initials: TJ
        photo:
        type: PhD Student, Huazhong University of Science and Technology
        period: Summer 2023 – Fall 2024

      - name: Song Wu
        initials: SW
        website: https://researchersongwu.github.io/
        photo:
        type: Independent Researcher
        period: Fall 2025 – Spring 2026

      - name: Sungju Yun
        initials: SY
        photo:
        type: Hanyang University
        period: Fall 2025 – Fall 2026

      - name: Jiyoun So
        initials: JS
        photo:
        type: Hanyang University
        period: Fall 2025 – Fall 2026

  - title: "Other Student Researchers"
    students:
      - name: Omar Saleme
        initials: OS
        photo:
        type: CAHSI REU, Universidad de Puerto Rico
        period: Fall 2023 – Spring 2024
        honors: Joined the MS in CyberSP program at UCF

      - name: Edelma Saenz
        initials: ES
        photo:
        type: CAHSI REU, UCF
        period: Spring 2023
        honors: Joined the MS in CyberSP program at UCF

      - name: Jourdan Beverly
        initials: JB
        photo:
        type: IUCRC Student, Indiana University
        period: Summer 2016
---

<div class="publications-page" markdown="0">

{% for group in page.student_groups %}

<h2>{{ group.title }}</h2>

<div class="student-grid">

{% for student in group.students %}

  <div class="student-profile">

    {% if student.photo %}
      <img class="student-photo"
           src="{{ student.photo | relative_url }}"
           alt="{{ student.name | escape }}">
    {% else %}
      <div class="student-photo student-placeholder">
        {{ student.initials }}
      </div>
    {% endif %}

    <div class="student-info">

      <div class="student-name">
        {% if student.website %}
          <a href="{{ student.website }}"
             target="_blank"
             rel="noopener">
            {{ student.name }}
          </a>
        {% else %}
          {{ student.name }}
        {% endif %}
      </div>

      <div class="student-type">
        {{ student.type }}
      </div>

      <div class="student-period">
        {{ student.period }}
      </div>

      {% if student.honors %}
        <div class="student-achievements">
          {{ student.honors }}
        </div>
      {% endif %}

    </div>
  </div>

{% endfor %}

</div>

{% endfor %}

</div>

<style>

.publications-page .student-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    column-gap: 1.5em;
    row-gap: 1.5em;
    margin: 1.2em 0 1.8em;
}

.publications-page .student-profile {
    display: flex;
    align-items: flex-start;
    gap: 0.8em;
}

.publications-page .student-photo {
    width: 80px;
    height: 100px;
    flex-shrink: 0;
    object-fit: cover;
    margin: 0;
}

.publications-page .student-placeholder {
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: #f0f2f4;
    color: #8493a0;
    font-size: 1.4em;
}

.publications-page .student-info {
    min-width: 0;
    line-height: 1.5;
    overflow-wrap: anywhere;
}

.publications-page .student-name {
    color: #284d6c;
    font-size: 1.05em;
    font-weight: 600;
    margin-bottom: 0.15em;
}

.publications-page .student-type {
    color: #333333;
    font-size: 0.95em;
}

.publications-page .student-period {
    color: #454b52;
    font-size: 0.9em;
}

.publications-page .student-achievements {
    color: #454b52;
    font-size: 0.9em;
    margin-top: 0.3em;
}

@media (max-width: 700px) {
    .publications-page .student-grid {
        grid-template-columns: 1fr;
    }
}

</style>
