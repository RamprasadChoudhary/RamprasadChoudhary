<!-- ============================== HERO ============================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1f6feb&height=200&section=header&text=Ram%20Prasad%20Choudhary&fontSize=44&fontColor=e6edf3&fontAlignY=36&desc=Software%20Development%20Engineer%20%40%20TruEstate&descSize=17&descAlignY=58&descColor=8b949e" width="100%" alt="Ram Prasad Choudhary banner" />
</p>

<p align="center">
  <a href="https://github.com/RamprasadChoudhary">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=22&duration=3200&pause=900&color=58A6FF&center=true&vCenter=true&width=620&lines=Software+Development+Engineer;Backend+Engineer;Problem+Solver" alt="Software Development Engineer | Backend Engineer | Problem Solver" />
  </a>
</p>

<p align="center">
  <!-- TODO: replace ram-prasad-choudhary with your LinkedIn profile handle -->
  <a href="https://www.linkedin.com/in/ram-prasad-choudhary/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/RamprasadChoudhary"><img src="https://img.shields.io/badge/GitHub-161b22?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <img src="https://img.shields.io/badge/DSA-800%2B%20Problems-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" alt="800+ DSA problems solved" />
</p>

---

## About Me

I'm a **Software Development Engineer at TruEstate** in Bangalore, where I lead a 5-member engineering team across CRM, payments, backend and customer-facing products. I graduated with a **B.Tech in Computer Science and Engineering from IIIT Nagpur (2025)**.

My work centres on **backend engineering and distributed systems**: services that stay up, scale cleanly, and move work off the request path with queues and event streams.

- **Currently:** building NestJS and TypeScript services, payment workflows and BigQuery pipelines on Google Cloud at TruEstate
- **Interested in:** distributed systems, event-driven architecture, system design, cloud infrastructure
- **Practice:** 800+ DSA problems across LeetCode, GeeksforGeeks and CodeChef

---

## Technology Stack

**Languages**
<br/>
<img src="https://skillicons.dev/icons?i=java,cpp,js,ts,py&theme=dark" alt="Java, C++, JavaScript, TypeScript, Python" />

**Backend**
<br/>
<img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,fastapi,django&theme=dark" alt="Node.js, NestJS, Express.js, FastAPI, Django" />

**Frontend & Mobile** (React.js, React Native)
<br/>
<img src="https://skillicons.dev/icons?i=react&theme=dark" alt="React and React Native" />

**Databases**
<br/>
<img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb,firebase,redis&theme=dark" alt="MySQL, PostgreSQL, MongoDB, Firestore, Redis" />

**Cloud & DevOps** (GCP: App Engine, Cloud Run, Cloud SQL, BigQuery, Cloud Storage, Pub/Sub)
<br/>
<img src="https://skillicons.dev/icons?i=gcp,docker,kubernetes,firebase&theme=dark" alt="Google Cloud Platform, Docker, Kubernetes, Firebase" />

**Auth & Integrations:** Firebase Authentication, Firebase Admin SDK, JWT, Meta APIs, Razorpay, webhooks with HMAC verification

**Messaging, ORM & Tools** (Kafka, BullMQ, Prisma, Git, GitHub, Postman)
<br/>
<img src="https://skillicons.dev/icons?i=kafka,prisma,git,github,postman&theme=dark" alt="Kafka, Prisma, Git, GitHub, Postman" />

---

## Experience & Impact

### Software Development Engineer, TruEstate
<sub>Bangalore, India · Apr 2025 – Present (Full-Time & Internship)</sub>

- **Technical leadership:** lead a 5-member team across CRM, payments, backend and customer-facing products, and mentor engineers and interns through design, reviews and production delivery.
- **Backend architecture:** architect **Node.js, TypeScript and NestJS** services for a real-estate CRM supporting **50+ agents**, using a layered controller-service-repository design to maintain **99.9% uptime**.
- **Cloud infrastructure:** run containerized services with **Docker on Google Cloud App Engine and Cloud Run**, improving overall platform performance by **45%**.
- **Asynchronous processing:** built **BullMQ** job queues for OCR document processing and third-party portal adapters, so long-running work no longer blocks API requests.
- **Payment systems:** integrated payment gateways with idempotent webhook handling and **HMAC verification**, and automated reconciliation. This cut reconciliation errors by **30%** and manual effort by **40%**.
- **Data engineering:** built **BigQuery** pipelines that process about **80% of monthly transactions**, cutting report generation time by **40%**.
- **CRM & customer products:** automated lead capture, payment, invoice and customer-update workflows, integrated **Meta APIs**, and shipped website features behind about **30% of company revenue** from organic traffic.
- **Data & documents:** designed **MySQL** schemas with **Prisma ORM**, and built document upload, compression and storage with Ghostscript, Sharp and Firebase Storage.

### Backend Developer Intern, Bi Hub Solution
<sub>Remote · Feb 2025 – Mar 2025</sub>

- **ETL pipelines:** built ETL pipelines with **Apache NiFi, PostgreSQL and Apache Iceberg** to process **1TB+ datasets**.
- **Distributed processing:** developed **FastAPI** services and distributed data pipelines with **Kafka and PySpark**, improving processing throughput by **30%**.

### Education & Achievements

- **B.Tech, Computer Science and Engineering**, IIIT Nagpur (2021 – 2025)
- **800+ DSA problems** solved across LeetCode, GeeksforGeeks and CodeChef

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/RamprasadChoudhary/payment-notification-engine">Payment Notification Engine</a></h3>
      <p>Event-driven payment pipeline (in progress). Payment state changes are published to Kafka, keyed by <code>payment_id</code> so events for one payment stay in order. The design uses idempotent producers, a dead-letter topic with exponential-backoff retries, Redis for idempotency keys, and a PostgreSQL ledger.</p>
      <p>
        <img src="https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
        <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" />
        <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/RamprasadChoudhary/videoTube">VideoTube</a></h3>
      <p>Video-sharing platform backend. It covers JWT auth with refresh tokens, video, avatar and cover uploads via Multer and Cloudinary, channel subscriptions, likes, comments, watch history and a creator dashboard. Data retrieval is built on MongoDB aggregation pipelines, and the REST APIs handle 500+ requests/sec.</p>
      <p>
        <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
        <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
        <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
        <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" />
        <img src="https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/RamprasadChoudhary/FAQ_manager">Multilingual FAQ System</a></h3>
      <p>Django REST API for FAQs in English, Hindi and Bengali. Translation is automatic through the Google Translate API, answers use a WYSIWYG editor and responses are cached in Redis. It ships with Docker Compose alongside PostgreSQL and Redis.</p>
      <p>
        <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
        <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/RamprasadChoudhary/2AM_9086">E-commerce Platform</a></h3>
      <p>Full-stack store with a React and Redux frontend and a Django REST Framework backend. It has JWT authentication, a product catalogue, reviews, orders with order items, and shipping addresses.</p>
      <p>
        <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
        <img src="https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white" />
        <img src="https://img.shields.io/badge/Django_REST-092E20?style=flat-square&logo=django&logoColor=white" />
        <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

---

## GitHub Statistics

<p align="center">
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=RamprasadChoudhary&theme=github_dark" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=RamprasadChoudhary&layout=compact&langs_count=8&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=58a6ff" alt="Most used languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=RamprasadChoudhary&theme=github-dark-blue&hide_border=true&background=0d1117&ring=58a6ff&fire=58a6ff&currStreakLabel=58a6ff" alt="GitHub streak" />
</p>

<p align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=RamprasadChoudhary&theme=github_dark" alt="Contribution activity" />
</p>

---

## Problem Solving

<p>
  <img src="https://img.shields.io/badge/Total_Solved-800%2B-58a6ff?style=for-the-badge" alt="800+ solved" />
  <a href="https://leetcode.com/u/RAM_PRASAD_CHOUDHARY/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="https://www.geeksforgeeks.org/profile/ram_9086"><img src="https://img.shields.io/badge/GeeksforGeeks-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" /></a>
  <a href="https://www.codechef.com/users/ram_9086"><img src="https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=codechef&logoColor=white" alt="CodeChef" /></a>
</p>

<p align="center">
  <a href="https://leetcode.com/u/RAM_PRASAD_CHOUDHARY/">
    <img src="https://leetcard.jacoblin.cool/RAM_PRASAD_CHOUDHARY?theme=dark&font=Inter&ext=heatmap&border=0&radius=10" alt="LeetCode stats" />
  </a>
</p>

---

## Connect With Me

I'm open to conversations about **backend engineering, distributed systems and SDE roles**.

<p>
  <a href="https://www.linkedin.com/in/ram-prasad-choudhary/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/RamprasadChoudhary"><img src="https://img.shields.io/badge/GitHub-Follow-161b22?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://leetcode.com/u/RAM_PRASAD_CHOUDHARY/"><img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="mailto:ramchoudhary90860@gmail.com"><img src="https://img.shields.io/badge/Email-ramchoudhary90860%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="tel:+919785731728"><img src="https://img.shields.io/badge/Phone-%2B91%209785731728-25D366?style=for-the-badge&logo=phone&logoColor=white" alt="Phone" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,100:0d1117&height=110&section=footer" width="100%" alt="" />
</p>
