# ASP.NET Core Roadmap

> الإصدار الثالث (V3) — Created with love
> إعداد: [Abdelrahman Mohamed Mahmoud](https://www.linkedin.com/in/abdelrahman-mohamed14/) و [Mahmoud S ElGendy](https://www.linkedin.com/in/mah-s-elgendy/)

---

## مقدمة

تراك الـ.NET من أكبر وأقوى التراكات في عالم البرمجة، لأنه بيوفّرلك القدرة على بناء أنواع مختلفة من التطبيقات زي: MVC، وWeb API، وDesktop Applications، وGames، وغيرها.

لكن في المرجع ده، ركّزنا بشكل أساسي على تطبيقات الويب باستخدام تكنولوجيا ASP.NET Core، لأنها الأكثر طلبًا في سوق العمل حاليًا، مع وجود بعض المصادر الجانبية الخاصة بتطبيقات الـDesktop سواء بالـWPF أو WinForm.

نظّمنا المحتوى في تسلسل منطقي يغطي المهارات والمفاهيم اللي المفروض تتعلمها خلال رحلتك المهنية بالكامل، سواء كنت ناوي تكون:

- Backend Developer / Backend Engineer
- Full Stack Developer

هتلاقي في المرجع كل المصادر اللي ممكن تحتاجها لأي Topic أو Technology داخل مجال الـ.NET من كورسات وكتب وقنوات يوتيوب ومواقع تعليمية، مع روابط مباشرة لكل مصدر علشان تقدر توصل له بسهولة بدون ما تتوه.

كل المصادر دي مجربة ومضمونة، سواء بترشيحات منّا أو من مطورين محترفين في المجال.

اقرأ الوصف المصاحب لكل كورس أو مصدر، علشان تختار اللي يناسب مستواك وتمشي بالترتيب الصحيح، لأن بعض الكورسات مرتبطة ببعض.

المرجع ده معمول مخصوص علشان يكون دليلك الكامل في رحلتك لتعلم .NET، بحيث في أي مرحلة تقول فيها "مش عارف أذاكر إيه أو أبدأ منين"، تقدر تفتح المرجع وتلاقي كل حاجة جاهزة قدامك، بالترتيب والمصدر، من غير ما تحتاج تسأل حد أو تدور كتير.

**موفق بإذن الله في رحلة تعلمك يا صديقي**

---

## المحتوى

| # | القسم |
|---|-------|
| 1 | [Introduction](#1-introduction) |
| 2 | [HTML & CSS](#2-html--css) |
| 3 | [Bootstrap](#3-bootstrap) |
| 4 | [JavaScript](#4-javascript) |
| 5 | [Git & GitHub](#5-git--github) |
| 6 | [C#](#6-c) |
| 7 | [OOP](#7-oop) |
| 8 | [SOLID Principles](#8-solid-principles) |
| 9 | [Database](#9-database) |
| 10 | [LINQ](#10-linq) |
| 11 | [EF Core (ORM)](#11-ef-core-orm) |
| 12 | [Dapper (ORM)](#12-dapper-orm) |
| 13 | [Unit Testing](#13-unit-testing) |
| 14 | [ASP.NET Core](#14-aspnet-core) |
| 15 | [ASP.NET Core Projects](#15-aspnet-core-projects) |
| 16 | [Important Topics in .NET](#16-important-topics-in-net) |
| 17 | [Agile](#17-agile) |
| 18 | [Frontend (Angular / React / Vue)](#18-frontend) |
| 19 | [Design Patterns](#19-design-patterns) |
| 20 | [Clean Architecture](#20-clean-architecture) |
| 21 | [Vertical Slice Architecture](#21-vertical-slice-architecture) |
| 22 | [Docker](#22-docker) |
| 23 | [SignalR](#23-signalr) |
| 24 | [Cloud: Azure / AWS / GCP](#24-cloud-azure--aws--gcp) |
| 25 | [DDD](#25-ddd) |
| 26 | [TDD](#26-tdd) |
| 27 | [MongoDB / PostgreSQL / MySQL / Redis](#27-nosql--sql-databases) |
| 28 | [Web API Architectural Styles](#28-web-api-architectural-styles) |
| 29 | [Message Brokers](#29-message-brokers) |
| 30 | [Kubernetes](#30-kubernetes) |
| 31 | [Terraform](#31-terraform) |
| 32 | [Microservices](#32-microservices) |
| 33 | [Elasticsearch](#33-elasticsearch) |
| 34 | [Topics أخرى](#34-topics-أخرى) |
| 35 | [WPF & WinForm](#35-wpf--winform) |
| 36 | [Docs & Trainings](#36-docs--trainings) |
| 37 | [قنوات يوتيوب](#37-قنوات-يوتيوب) |
| 38 | [الكتب](#38-الكتب) |

---

## 1. Introduction

انا عايزك تسمع التلاتة علشان تغطي كل الافكار اللي هتحددها وتذاكرها في المستقبل لإنهم فيهم تفاصيل مختلفة ومهمة.

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Codographia | أفضل فيديو انصحك تسمعه قبل ما تبدأ في التراك ككل، هيمهدلك الدنيا بشكل كبير، وباشمهندس أحمد محي مبدع جداً في تقديمه صراحة | مجاني | [YouTube](https://www.youtube.com/watch?v=oRzjtOJGvWA) |
| Metigator | بيتكلم عن كافة المواضيع اللي المفروض تغطيها في التراك | مجاني | [YouTube](https://www.youtube.com/watch?v=6xe5elw7JCY&list=PL4n1Qos4Tb6RTBCFt9Qa3y-4RoGSVc4F-&index=3) |
| Ed Andersen | هنا بيتكلم عن الـRed Flags واهم الكتب في عالم الـ.NET كأساس قوي توقف عليه | مجاني | [YouTube](https://www.youtube.com/watch?v=Vu_Naq3iWUA) |

> **ملحوظة:** لو كان معاك نسخة أقدم من المرجع ده، الفيديو ده أحدث عن الموجود قبله.
>
> **ملحوظة:** لو إنت مركز على الـAPI فقط في خطتك، ذاكر الجزء الخاص بالـHTML فقط وتقدر تعمل Skip لـCSS – Bootstrap – JavaScript، ولو هتركز على MVC, API & Full-Stack يبقي تذاكرهم من دلوقتي أفضل.

## 2. HTML & CSS

**HTML:**

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Elzero Web School | دي كورسات الـHTML، تقدر تستكفي بأي واحد فيهم، اختار اللي ترتاح معاه في الشرح | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLDoPjvoNmBAw_t_XWUFbBX-c9MafPk9ji) |
| Abdelrahman Gamal | دي كورسات الـHTML، تقدر تستكفي بأي واحد فيهم، اختار اللي ترتاح معاه في الشرح | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLknwEmKsW8OtLRQPTLms79499meY2D6ij) |

**CSS:**

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Elzero Web School | دي كورسات الـCSS، تقدر تستكفي بأي واحد فيهم، اختار اللي ترتاح معاه في الشرح | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLDoPjvoNmBAzjsz06gkzlSrlev53MGIKe) |
| Abdelrahman Gamal | دي كورسات الـCSS، تقدر تستكفي بأي واحد فيهم، اختار اللي ترتاح معاه في الشرح | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLknwEmKsW8Os7rKViMCL8x6irVJT7McSS) |

## 3. Bootstrap

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Official Docs | يفضل إنك تتعلمها من الـDocs الرسمية بتاعتهم أو موقع W3School، تقدر تختار واحد منهم لو تحب، ولكن الـDocs الرسمية بتاعتهم جميلة وواضحة جداً | مجاني | [Bootstrap Docs](https://getbootstrap.com/docs/5.3/getting-started/introduction/) |
| W3Schools | — | مجاني | [W3Schools](https://www.w3schools.com/bootstrap5/) |
| أكاديمية ترميز | أكاديمية ترميز، وفيه الكورس ده كويس جداً | مجاني | [YouTube](https://www.youtube.com/watch?v=65EFKUpYk2A) |

## 4. JavaScript

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Elzero Web School | الكورسين دول تقدر تستكفي بواحد فيهم في البداية، ولكن إلقي نظرة على الكورس اللي بعدهم أولاً قبل ما تبدأ | مجاني | [YouTube](https://www.youtube.com/watch?v=GM6dQBmc-Xg&list=PLDoPjvoNmBAx3kiplQR_oeDqLDBUDYwVv) |
| Abdelrahman Gamal | الكورسين دول تقدر تستكفي بواحد فيهم في البداية، ولكن إلقي نظرة على الكورس اللي بعدهم أولاً قبل ما تبدأ | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLknwEmKsW8OuTqUDaFRBiAViDZ5uI3VcE) |
| Jonas Schmedtmann | أفضل وأشمل كورس ولكنه طويل جداً، فلو معاك وقت تقدر تبدأ بيه وتستكفي بيه، ولو مش معاك وقت تقدر تاخد أي كورس من الموجودين فوق وتبقي تذاكره بعدين، ولكنه هيخليك متمكن جداً منها | مدفوع | [Udemy](https://www.udemy.com/course/the-complete-javascript-course/) |

## 5. Git & GitHub

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Metigator | الكورسين التاليين واحد لباشمهندس عصام عبدالنبي والأخر لباشمهندس أحمد سامي، هتختار منهم واحد فقط، الإتنين مغطيين نفس الأفكار تقريباً، واختار اللي ترتاح معاه في الشرح، الإتنين ممتازين، وطبعاً كورس باشمهندس أحمد سامي أطول شوية لإنه مليان نظري شوية وبيشرح تفاصيل كتير وقد لا تكون محتاجه كمبتدئ | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6R4guGC4oX_PZVt8E8XpvqE) |
| بالعربي Big Data | — | مجاني | [YouTube](https://www.youtube.com/watch?v=Q6G-J54vgKc) |
| Maximilian Schwarzmüller | أشمل كورس ليها، وهيوصلك إنك تبقي متمكن جداً منها، تقدر تبدأ بيه وتستكفي بيه، وتقدر تاخد كورس من اللي موجودين فوق وترجعله بعدين، ولكنه كورس ممتاز حقيقة | مدفوع | [Udemy](https://www.udemy.com/course/git-github-practical-guide/) |

## 6. C#

> الكورسات التالية إنت هتاخد منها كورس واحد فقط، فذاكر اللي ترتاح لشرحه، الكورسات كلها ممتازة.

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Metigator | أشمل وأفضل كورس من وجهه نظري لباشمهندس عصام عبدالنبي، ولكنه محتاج حد يكون عنده خلفية برمجية سابقة، علشان بيتعمق شوية في التفاصيل | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6SWPbJNpiznp-Ok4A8J_23l) |
| Passionate Coders 1 | الكورسين الخاصين ببشمهندس محمد المهدي، هتذاكر الإتنين | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NT0H8J71qe7edwRpAirfqOI) |
| Passionate Coders 2 | الكورسين الخاصين ببشمهندس محمد المهدي، هتذاكر الإتنين | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NQYhO7NqlBTrJX_Nsk3SmyY) |
| Codographia 1 | الكورسين الخاص باشمهندس أحمد محى، هتذاكر الإتنين، بس خلي بالك الكورس الثاني فيه حاجات مكررة من الكورس الأول، فالترتيب مش مظبوط نوعاً ما | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhCU9l7examhVrARmXHHRrLR) |
| Codographia 2 | الكورسين الخاص باشمهندس أحمد محى، هتذاكر الإتنين، بس خلي بالك الكورس الثاني فيه حاجات مكررة من الكورس الأول، فالترتيب مش مظبوط نوعاً ما | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhBbnebNayUDYlQJRBKwZKlo) |
| Piece of Cake Dev 1 | الكورسات الخاصة بباشمهندس هشام مدحت، مقسم الـC# لمستويات، هتذاكرهم كلهم | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLfHpC6JZ316dbrFn-jAwMBZwMqkcAabWB) |
| Piece of Cake Dev 2 | الكورسات الخاصة بباشمهندس هشام مدحت، مقسم الـC# لمستويات، هتذاكرهم كلهم | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLfHpC6JZ316f6YXKyux0dHjJXA0Kg38p7) |
| Piece of Cake Dev 3 | الكورسات الخاصة بباشمهندس هشام مدحت، مقسم الـC# لمستويات، هتذاكرهم كلهم | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLfHpC6JZ316ciHMql4eXK1zfzuttajevf) |
| Piece of Cake Dev 4 | الكورسات الخاصة بباشمهندس هشام مدحت، مقسم الـC# لمستويات، هتذاكرهم كلهم | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLfHpC6JZ316dwb3MN8W6XuBuyaTA8RVaW) |
| freeCodeCamp | الكورس ده معتمد بشهادة من ميكروسوفت، انصحك بعد ما تاخد أي كورس من اللي فوق تدخل تذاكره، الكورس ده مش كبير وتقدر تاخد الشهادة بعده بإمتحان مجاني، خصوصاً لو ذاكرت أي كورس من الكورسات اللي فوق مش هياخد منك وقت خالص | مجاني | [freeCodeCamp](https://www.freecodecamp.org/news/free-microsoft-c-sharp-certification/) |
| Problem Solving | في البوست ده هتلاقي Problems مهمة لازم تخليها في بالك وتحل منها مع الوقت بالـC# | — | [LinkedIn](https://www.linkedin.com/posts/abdelrahman-mohamed14_problem-solving-roadmap-activity-7383125598442868736-CQVa/) |

## 7. OOP

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Metigator | من الـPlaylists المميزة حقيقي، وبتبدأ معاك بداية ممتازة صراحة، وبتدرج معاك لحد تطبيق عملي ممتاز | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6QqbzOaDvrEAW8C9LN9VSzj) |
| Piece of Cake Dev | كل الأفكار الخاصة بالـOOP، والمميز فيها إنه موجود في الأخر 3 مشاريع كويسين جداً هيثبتوا عندك كل الأفكار تقريباً | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLfHpC6JZ316f6YXKyux0dHjJXA0Kg38p7) |
| Passionate Coders | بتوضحلك مبادئ الـOOP الأربعة بشكل مبسط لكن غير متعمق | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NQumtM4rQc77yjbkZcGOTX5) |

## 8. SOLID Principles

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Metigator 1 | الأول هو Playlist شاملة لكل الـDesign Principles بمثال فعلي على كل حاجة، وهي الأقرب لقلبي صراحة | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6ThSyydEJTm7xJ3qEwE8Oyu) |
| Metigator 2 | الثانية هي Workshop بتوضيح فعلي إذاي استخدام الـSOLID بيأثر معاك بشكل إيجابي في الأنظمة اللي بتبنيها | مجاني | [YouTube](https://www.youtube.com/watch?v=c_UnR7F900s) |
| Passionate Coders | بتوضحلك الـ5 مبادئ بتطبيق عملي على كل مبدأ | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NRT1GmH2EJ-o-2_ILFM9feq) |

## 9. Database

> صراحة الكورسات التالية كلها ممتازة، ولكن اسمع نصيحتي وتدرج فيها كالتالي:

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Mohamed El Desouki | هتاخد كورس واحد فقط من الكورسات دي كبداية، وكلهم بـ MS SQL Server | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL1DUmTEdeA6J6oDLTveTt4Z7E5qEfFluE) |
| Metigator | هتاخد كورس واحد فقط من الكورسات دي كبداية، وكلهم بـ MS SQL Server | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6RP_OovpgjoHLkCVaYFy-aj) |
| Mahara Tech 1 | — | مجاني | [Mahara Tech](https://maharatech.gov.eg/course/view.php?id=740) |
| Mahara Tech 2 | — | مجاني | [Mahara Tech](https://maharatech.gov.eg/course/view.php?id=2305) |
| Mahara Tech 3 | — | مجاني | [Mahara Tech](https://maharatech.gov.eg/course/view.php?id=2288) |
| Problem Solving | هنا هتلاقي 50 Problem تخليها في دماغك وتحلها مع الوقت | — | [LeetCode SQL 50](https://leetcode.com/studyplan/top-sql-50/) |

> الكورسات التالية هتاخد منهم واحد فقط، ومش شرط تاخده في الأول، ولكنها مهمة للتعمق في الـDatabase، فلازم تذاكرها دلوقتي أو بعدين لو عايز تبقي Backend Engineer قوي ومتمكن.

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Hussein Nasser | واحد من أفضل وأشمل الكورسات لـDatabase، وهتفهم كل حاجة من مكان واحد | مدفوع | [Udemy](https://www.udemy.com/course/database-engines-crash-course/) |
| Tech Vault 1 | باشمهندس عمرو الحلو بيقدم مجموعة Playlists ممتازة وبالعربي كمان، ولا تقل قيمة عن كورسات موجودة أخرى مذكورة في نفس القايمة، ده غير شرحه محبب لقلبي جداً | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLE8kQVoC67Py5LnCUHp_wp2uzbaBZWSmx) |
| Tech Vault 2 | باشمهندس عمرو الحلو بيقدم مجموعة Playlists ممتازة وبالعربي كمان، ولا تقل قيمة عن كورسات موجودة أخرى مذكورة في نفس القايمة، ده غير شرحه محبب لقلبي جداً | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLE8kQVoC67PzGwMMsSk3C8MvfAqcYjusF) |
| Tech Vault 3 | باشمهندس عمرو الحلو بيقدم مجموعة Playlists ممتازة وبالعربي كمان، ولا تقل قيمة عن كورسات موجودة أخرى مذكورة في نفس القايمة، ده غير شرحه محبب لقلبي جداً | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLE8kQVoC67PzNdFSsYm-af0j8qeV8l2fW) |
| Tech Vault 4 | باشمهندس عمرو الحلو بيقدم مجموعة Playlists ممتازة وبالعربي كمان، ولا تقل قيمة عن كورسات موجودة أخرى مذكورة في نفس القايمة، ده غير شرحه محبب لقلبي جداً | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLE8kQVoC67PwDlBRwm2QrKk5Go7p_zHPL) |
| Tech Vault 5 | باشمهندس عمرو الحلو بيقدم مجموعة Playlists ممتازة وبالعربي كمان، ولا تقل قيمة عن كورسات موجودة أخرى مذكورة في نفس القايمة، ده غير شرحه محبب لقلبي جداً | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLE8kQVoC67Py5LnCUHp_wp2uzbaBZWSmx) |
| Eng/Hammad Post | المجموعة دي أنا مكنتش اعرفها وما ذاكرتهاش من قبل، ولكنها بترشيح إستاذنا الكبير باشمهندس محمد حماد، وهسيبلك برضوا لينك البوست اللي ذكرها فيها، ولازم تقرأه قبل ما تبدأ في أي كورس هنا لإنه بيديك ترشيحات لكتب مع الكورسات دي وفادني جداً | — | [LinkedIn](https://www.linkedin.com/posts/mohamed-hammad-a720a622_%D8%A7%D8%B9%D8%A7%D8%AF%D8%A9-%D9%86%D8%B4%D8%B1-%D8%B3%D8%A8%D8%A8-%D8%A7%D8%B9%D8%A7%D8%AF%D8%A9-%D8%A7%D9%84%D9%86%D8%B4%D8%B1-%D8%AD%D8%A7%D8%AC%D8%AA%D9%8A%D9%86-%D8%A7%D9%86%D9%8A-%D8%A8%D8%AA%D9%84%D9%82%D9%8A-activity-7309523844011122688-vIRG/) |
| CMU Database 1 | — | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYDBpQnSymaectKjxCy6BYq) |
| CMU Database 2 | — | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLSE8ODhjZXjYa_zX-KeMJui7pcN1rIaIJ) |
| CMU Assignments | — | مجاني | [Assignments](https://15445.courses.cs.cmu.edu/spring2025/assignments.html) |

## 10. LINQ

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Metigator | هتاخد كورس واحد من دول، فاختار اللي ترتاح لشرحه، ولكن حتى لو هتبدأ مع باشمهندس محمد الهلالي عايزك تشوف أول 3 فيديوهات من كورس باشمهندس عصام عبدالنبي | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6Sj1Y4xJuJoWCuqleeG2yt6) |
| DevCreed | — | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL62tSREI9C-c8OrLP_atJC_2PXqHKnUme) |

## 11. EF Core (ORM)

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Metigator | أشمل كورس، والمميز فيه انه بيديك نظرة على الـADO.NET في البداية والـORMs المختلفة عن الـEF Core زي Dapper وNHibernate قبل ما تبدأ، ومليان تفاصيل حقيقي | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6QZkbTWJx7wHqEABP8Pg6uv) |
| DevCreed | كورس محترم جداً، ويعتبر شارح الـLINQ معاها لكن بشكل مش منفرد | — | [DevCreed](https://www.devcreed.net/courses/) |

## 12. Dapper (ORM)

> لو ذاكرت EF Core مع باشمهندس عصام عبدالنبي أكيد عرفت Dapper، ولو ما ذاكرتهاش معاه اتفرج على الفيديو معاه وبعدين تعالي ابدأ هنا علشان يسهل عليك.
>
> هتلاقيني في البداية ضايفلك كورس هيمكنك من التعامل مع Dapper وتعمل CRUD App، وبعدها إذاي تعملها Implement مع Generic Repository Pattern وده مهم جداً معاها.

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Patrick God | كورس الـDapper (CRUD App) | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLF1jhYUTnHo4im4bJTTt8atBl54kQUgCF) |
| Code Maze | Implement للـGeneric Repository Pattern معاها | مجاني | [YouTube](https://www.youtube.com/watch?v=C763K-VGkfc&ab_channel=CodeMaze) |

## 13. Unit Testing

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Metigator 1 | هتذاكر الكورسين دول وهم كافيين انهم يحطوا رجلك في أول طريق الـTesting، بس تذاكر الاتنين بالترتيب كدا علشان تبدأ توضحلك الأمور | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6RrQpmpGWALaE1PVvWR8d3A) |
| Passionate Coders 2 | هتذاكر الكورسين دول وهم كافيين انهم يحطوا رجلك في أول طريق الـTesting، بس تذاكر الاتنين بالترتيب كدا علشان تبدأ توضحلك الأمور | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NS2O4QeWFVHOOALoehl22vU) |
| Teddy Smith | كمان عندك الكورسين دول مميزين صراحة وفيهم أفكار مختلفة في الـTesting، ولكن لو هتاخد أي كورس مدفوع قدام هتلاقي اغلب الكورسات مغطية الأجزاء دي، فلو حابب تذاكر Unit Testing بشكل أكبر تقدر تتوجه ليهم | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL82C6-O4XrHeyeJcI5xrywgpfbrqdkQd4) |
| Raw Coding | كمان عندك الكورسين دول مميزين صراحة وفيهم أفكار مختلفة في الـTesting | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLOeFnOV9YBa4Q1a7V5jWTGG9RSpKMYTpK) |

## 14. ASP.NET Core

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Codographia (MVC & API) | الكورس ده شارح MVC فقط، وكمان شارح فيديو بسيط عن CRUD API | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhAjpkPCTpKXJoFGe2ZpYGUC) |
| Passionate Coders | الكورس ده شارح بشكل كويس جداً اغلب المفاهيم لحد ما تعمل API App | مجاني | [YouTube](https://www.youtube.com/watch?v=u6qKcApsX4E) |
| DevCreed | باشمهندس محمد الهلالي عامل كورسين محترمين، واحد API والأخر MVC، بس مدفوعين | مدفوع | [DevCreed](https://www.devcreed.net/courses/) |
| مدرس برمجة | الكورس نزل منه حوالي 40%، وباشمهندس عبدالرحمن محمد شغال عليه، تقدر تتابع الكورس من خلال اللينك وهو بيوعدنا انه هيكون رقم واحد بشكل مجاني | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NQ8E7cEqovH0zLYRJgJahGh) |
| ASP.NET Web API (Harsha Vardhan) | تبدأ تفهم الـAPIs من الكورس ده إنجلش وهندي، وربنا يصبر اللي يذاكر معاه | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLs4xH3XPr55jK27yARneMDwRWjn6vUX5-) |
| Harsha Vardhan | أحد أشمل وأفضل الكورسات، ولو اعتمدت عليه هتسيبك من أي كورس ASP.NET تاني، وشامل MVC وAPI، وكمان اعتمادك عليه هتضمن تحديثات مستمرة | مدفوع | [Udemy](https://www.udemy.com/course/asp-net-core-true-ultimate-guide-real-project) |
| Metigator 1 | — | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL3ewn8T-zRWgO-GAdXjVRh-6thRog6ddg) |
| Metigator 2 | أشمل وأفضل كورس شامل كل شيء عدا MVC، ولكنه بيعتمد فيه على Blazor، من الكورسات اللي لو اعتمدت عليها هيخليك غالباً ما تحتجش كورس ASP.NET آخر، ولكنه غالي شوية، ولكن باشمهندس عصام بينزل كوبونات لغير المقتدرين وخصومات | مدفوع | [Udemy](https://www.udemy.com/course/asp-net-core-true-ultimate-guide-real-project) / [مقدمة مجانية](https://www.youtube.com/watch?v=2VraSFzBWj4) |
| Metigator Community | هسيبلك لينك الـCommunity الخاص بيه علشان تكون متابع لو فيه خصومات | مجاني | [Teachable](https://metigator.teachable.com/p/mastering-asp-net-core-concepts-to-production-ready-apis/) / [Telegram](https://t.me/MetigatorEngineers) |

## 15. ASP.NET Core Projects

| المشروع | الوصف | النوع | التكلفة | الرابط |
|---------|-------|-------|---------|--------|
| Coding Courses | مشروع E-Commerce بالـASP.NET Core MVC بس، مشروع Monolith و Integration مع Paypal | MVC | مدفوع | [Udemy](https://www.udemy.com/course/aspnet-core-mvc-guide/) |
| Bhrugen Patel | مشروع E-Commerce بالـASP.NET Core MVC كذلك، ولكنه متطبق مع N-Tier Architecture و Integration مع Stripe | MVC | مدفوع | [Udemy](https://www.udemy.com/course/complete-aspnet-core-21-course) |
| Raw Coding | المشروع ده بيـ عمل Blog Site وهيعلمك حاجات تانية برضوا رغم بساطته. **ملحوظة:** المشروع ده قديم فمنصحكش تبدأ به علشان فيه حاجات مختلفة عن التحديثات الجديدة، فتعرف تميزها، ولكنه كويس | MVC | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLOeFnOV9YBa6dkT4-FxFXtS9Xr-mfE09y) |
| Jakub Kozera | انصحك بالمشروع ده، هيعمل معاك مشروع صغير ولكن شارح أفكار كتير جداً كويسة زي الـClean Architecture – CQRS – Testing، لحد ما تعمل Publish على Azure Cloud | API | مدفوع | [Udemy](https://www.udemy.com/course/aspnet-core-web-api-clean-architecture-azure/) |
| Neil Cummings | مشروع E-Commerce ASP.NET Core API مع Angular، ممتاز جداً وشامل كل حاجة | API | مدفوع | [Udemy](https://www.udemy.com/course/build-an-app-with-aspnet-core-and-angular-from-scratch/) |
| algorithm bytes | المشروع ده شامل Technologies كتير ومجاني، تقدر تلقي عليه نظرة وتطبق وراه، هيفيدك | API | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLroxM4FSDWG3F0F51Ov6a2LcTulpMkv1Y) |
| 40 Projects Ideas | هتلاقي هنا 40 مشروع بالـSource Code بتاعهم، وكمان 23 فكرة مشروع غيرهم بدون الـSource Code، تقدر تطبق مشاريع مع نفسك وترجع تشوف المشاريع دي اتعملت إذاي | أفكار | مجاني | [Code with C](https://www.codewithc.com/asp-net-projects-with-source-code/) |
| 5 Architecture Projects | هنا هتلاقي 5 مشاريع هتدربك على أشهر الـArchitectures المختلفة اللي لازم يكون عندك دراية بها حالياً أو في المستقبل، وتقدر كمان تعتبرها Templates جاهزة نوعاً ما | Architectures | مجاني | [Net Blueprints PDF](https://attachments.convertkitcdnn2.com/341605/06b40d82-313e-46f8-bdfb-1b8e0844ce32/net-blueprints.pdf) |

---

## 16. Important Topics in .NET

> الـTopics التالية دي لو ما أخدتهاش في كورس من الموجودين فوق تذاكرها من الكورسات دي، ولو ذاكرتها في أي كورس خلاص ما تذاكرهاش تاني.

| الموضوع | الوصف | التكلفة | الرابط |
|---------|-------|---------|--------|
| Repository Pattern & UnitOfWork | إتنين من أهم الـPatterns اللي المفروض تكون عارفهم | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL62tSREI9C-e6nQ47brLj00iSGddiee73) |
| Working with Files | الـPlaylist دي مميزة، هتساعدك إذاي تتعامل مع الـFiles بمختلف أنواعها، لازم تذاكرها | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLOeFnOV9YBa7hs4IXcDh8I20ySpic8-EE) |
| Rate Limiting | مفهوم مهم علشان تحمي السيرفر من الـDoS Attacks | مجاني | [YouTube](https://www.youtube.com/watch?v=bOfOo3Zsfx0&ab_channel=MohamadLawand) |
| Logging With Serilog | إذاي تتعامل مع الـLogs وتخزنها في الـ.NET | مجاني | [YouTube](https://www.youtube.com/watch?v=nVAkSBpsuTk) |
| Specification Pattern | واحد من أهم الـPatterns اللي لازم تكون عارفها لما يكون عندك Complex Filtration، بيساعدك جداً في تطبيق مفاهيم الـSOLID والـClean Architecture | مجاني | [YouTube](https://www.youtube.com/watch?v=bEyBtpnCqVY) |
| Minimal API 1 | طريقة جديدة من بداية .NET 6 لتبسيط إنشاء APIs أسرع اداءاً وابسط كوداً | مجاني | [YouTube](https://www.youtube.com/watch?v=lFo3Yy8Ro7w) |
| Minimal API 2 | طريقة جديدة من بداية .NET 6 لتبسيط إنشاء APIs أسرع اداءاً وابسط كوداً | مجاني | [YouTube](https://www.youtube.com/watch?v=gsAuFIhXz3g) |
| Fastendpoint | Framework مبني فوق الـMinimal API، ولكن الـStructure منظم اكتر وFeatures جاهزة، وهو معمول علشان تاخد أداء Minimal API مع تنظيم Controller | مجاني | [YouTube](https://www.youtube.com/watch?v=oqNu0xavAyc) |
| Hangfire | Background Jobs Technologies — ذاكرهم كلهم بحيث يكون معاك الأحدث لو اشتغلت على مشاريع جديدة وتكون فاهم الأقدم لو اشتغلت على مشاريع مبنية بالفعل | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL62tSREI9C-ccQuNXXAty3Vfxi0QcqCJP) |
| Quartz | Background Jobs Technologies — ذاكرهم كلهم بحيث يكون معاك الأحدث لو اشتغلت على مشاريع جديدة وتكون فاهم الأقدم لو اشتغلت على مشاريع مبنية بالفعل | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLzATctVhnsggHnboJ_FUtgsR4-KveqkzX) |
| TickerQ | Background Jobs Technologies — ذاكرهم كلهم بحيث يكون معاك الأحدث لو اشتغلت على مشاريع جديدة وتكون فاهم الأقدم لو اشتغلت على مشاريع مبنية بالفعل | مجاني | [YouTube](https://www.youtube.com/watch?v=x0dfj95Cj0U) |
| Benchmark .NET | إذاي تقيس أداء تطبيقات الـ.NET | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLMwkkoLA3KE8fkxP1-nKtCJeUV3g5yF9K) |
| Identity 1 | كورس حلو للـIdentity تبدأ به | مجاني | [YouTube](https://www.youtube.com/watch?v=tXUtSGvHMeg&ab_channel=FullstackDev) |
| Identity 2 | هتلاقي فيه تطبيق لكل الأفكار زي الـOAuth – SSO وأفكار تانية كتير | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLOeFnOV9YBa4yaz-uIi5T4ZW3QQGHJQXi) |
| Identity 3 | الـDocs الرسمية ليها من ميكروسوفت، وهتلاقي فيها كل شيء إنت محتاجه ينقصك بعد الكورسات المذكورة دي | مجاني | [Microsoft Docs](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity) |
| JWT | ممتاز من باشمهندس محمد الهلالي، تقدر تعتمد عليه جداً، هو شارح بالـ.NET 6، علشان الناس اللي هتسأل عادي ولا لأ، أها مفيش مشاكل عادي جداً مفيش اختلاف | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL62tSREI9C-eYNE1Pyw0yv1tETs5V8WGd) |
| Refresh Token | ممتاز من باشمهندس محمد الهلالي، تقدر تعتمد عليه جداً | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL62tSREI9C-foV0zXVpW_f0JNtTD6Wv2W) |
| Health Check 1 | الفيديوهين دول متقاربين، ولكن فيهم فكرة مختلفة، يهمني تلقي نظرة على الإتنين، وده واحد من أهم الأفكار اللي لازم تطبقها في مشاريع الـ.NET بتاعتك، خصوصاً في المشاريع الكبيرة هتلاقيه | مجاني | [YouTube](https://www.youtube.com/watch?v=4abSfjdzqms) |
| Health Check 2 | الفيديوهين دول متقاربين، ولكن فيهم فكرة مختلفة، يهمني تلقي نظرة على الإتنين | مجاني | [YouTube](https://www.youtube.com/watch?v=p2faw9DCSsY) |
| Interview Q1 | هتلاقي هنا Files فيها اسأله Interview خاصة بالـ.NET، وهحاول اشوف لو فيه Files مميزة عنهم هضيفهم في التحديثات الجاية للمرجع إن شاء الله، ولكن دول كافيين ووافين جداً، وما تعتمدش على الإجابات الموجودة، عايزك تشوف السؤال وتجاوبه من نفسك وما تحفظش أي إجابات موجودة | مجاني | [LinkedIn](https://www.linkedin.com/posts/mah-s-elgendy_200-c-interview-questions-activity-7286044716838629378-3l-7/) |
| Interview Q2 | اسأله Interview خاصة بالـ.NET | مجاني | [Google Drive](https://drive.google.com/file/d/1-1aj-ZBANaIsxBOi0KkS0N74CYeAhVUc/view) |
| Interview Advices | نصايح خاصة بالإنترفيو هتساعدك جداً | مجاني | [Telegram](https://t.me/Programming_Teacher/981/982) |
| CV Advices | نصايح خاصة بالـCV | مجاني | [Telegram](https://t.me/Programming_Teacher/273/278) |

### Prompt Engineering & Vibe Coding

> بما إننا الآن في عصر الـAI ولا غني عنه، فأنت لازم تلقي نظرة على الكورسات التالية اللي هتساعدك إذاي تستخدم الـAI في شغلك بإحترافية، ولازم تفهم إن البقاء للشخص اللي فاهم وبيعرف يستخدم الـAI مع الأساس القوي علشان يطلع حلول سليمة وسريعة.

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Prompt Engineering | الكورس ده بالنسبالي أساسي إن أي Developer يذاكره النهاردة، مفيش جدال | مجاني | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/) |
| MCP | الـMCP واحد من الـTopics اللي بقيت مستخدمة بكثرة النهاردة، ومهم تكون عارفها | مجاني | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/mcp-build-rich-context-ai-apps-with-anthropic/) |
| Claude Code | تتعرف على أفضل AI بيكتب Code وقت نزول المرجع ده | مجاني | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/claude-code-a-highly-agentic-coding-assistant/) |
| Replit 1 | — | مجاني | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/vibe-coding-101-with-replit/) |
| Replit 2 | — | مجاني | [YouTube](https://www.youtube.com/watch?v=jOtYtqHSd1M) |
| Windsurf | — | مجاني | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/build-apps-with-windsurfs-ai-coding-agents/) |
| Cursor | أشهرهم وأفضلهم هو Cursor | مجاني | [YouTube](https://www.youtube.com/watch?v=kcEi_4VCXHw) |
| Lovable | Lovable مميز جداً في الـFrontend Coding | مجاني | [YouTube](https://www.youtube.com/watch?v=iiFkPBW06uw) |
| Yahia Tech | شرح مميز من لـClaude Code & MCP بالعربي | مجاني | [YouTube](https://www.youtube.com/watch?v=wbHCWzc71Sk) |
| Fathy & Abusrea | تقدر تطلع على الـPlaylist دي لـClaude Code & MCP كذلك | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL0_C_32YKLpxc59CycdMTMCQpNbuWwazo) |

## 17. Agile

> واحدة من أهم النقاط اللي الشركات بتركز عليها مش هي مهاراتك الـTechnical فقط، لكن كمان قدرتك على فهم المشروع والتعامل مع الفريق وتنفيذ المهام بشكل منظم ضمن أسلوب إدارة مشاريع واضح. الموضوع مش بس إنك تعرف تكتب كود، لكن كمان إنك تفهم الـRequirements، وتعرف تشتغل داخل تيم، وتتعامل مع مراحل تطوير الـFeature من أول فكرة لحد التنفيذ والإطلاق، وده بالضبط دور أسلوب إدارة المشروع (Project Management Methodology) سواء كان Agile أو Waterfall.
>
> علشان كده مهم جدًا تبص على المصادر دي بعين الاعتبار، حتى لو لسه ما اشتغلتش في شركة قبل كده، لأن فهمك للـAgile هيساعدك جدًا وقت الـInterview والمحاور هيحس إنك شخص فاهم البيزنس والسياق العام، وإنك مش هتتعبه في التأقلم وهتندمج بسرعة مع الفريق.

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Index Academy | الكورس ده كبداية كويس، ويهمني تتفرج عليه حتى لو هتتفرج على الباقي بالتدريج بعدين | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLDQ11FgmbqQNwYkr1tQNwR7QOYz_uDZFo) |
| Haitham alnaeb | المحاضرة دي كويسة جداً كذلك وهتفيدك كتير | مجاني | [YouTube](https://www.youtube.com/watch?v=xb7AD9u1sNU) |
| Mohamed Hamza | المجموعة دي من باشمهندس محمد حمزة، اللي الصراحة شخص قوي جداً بشوفه في موضوع الـProject Management، هتستفيد منه جداً | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL1ASEVXhIFCSEkjDmD66V0aCzr6LYJIcS) |
| مرن بودكاست | البودكاست ده كذلك لباشمهندس سامح دعبس هيفيدك جداً | مجاني | [YouTube](https://www.youtube.com/watch?v=97VkGO9qG4s) |
| Agile بالعربي | الكورس ده خفيف لطيف ظريف | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLcdCk5ljWQ-p3t9E_vPcGzZMGLoAeRUO5) |
| Dr.AmrOkasha | الكورس ده محترم وشامل جداً ومتعمق وبيتكلم عن تفاصيل كتير | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL9Wuw9rXYbzA2qrRg26qtFAg792p23pv7) |

> **مبروك** — كدا نقولك انت بقيت تقريباً **Junior Backend .NET Developer**.
>
> دلوقتي قدامك خيارين: أما تتعمق في الـBackend وتبدأ تتعلم حاجات Advanced أكتر، أو تتجه إنك تتعلم Frontend علشان تكون Full-Stack. وطبعاً الخيار خيارك في النهاية، انت ممكن تبدأ في جزء وتكمل جزء تاني بعدين، ولكن انت من دلوقتي تقدر تقدم على شغل وتعمل اللي عليك، هنديك مصادر للاتنين وانت اتجه زي ما تحب.

## 18. Frontend

### Frontend Roadmap

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Elzero Web School | باشمهندس أسامة الزيرو، الله يجازيه خير، عامل كل اللي تحتاجه علشان تبقي Frontend Developer، تقدر تعتمد على المسار ده في كل شيء، ولكنه شارح Vue أول ما توصل لحد عندها تقدر تبدأ أي Frontend Framework من اللي تحت دول، ولكن في حالة الانجولار مش هتستخدم JavaScript وتعتمد TypeScript، اما الباقيين عادي | مجاني | [Elzero Track](https://elzero.org/tracks/front-end/) |

### Angular & TypeScript

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Elzero Web School (TypeScript) | زي ما اتفقنا لو هتتخصص Angular لازم تذاكر TypeScript لإنها بتعتمد عليها | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLDoPjvoNmBAy532K9M_fjiAmrJ0gkCyLJ) |
| Maximilian Schwarzmüller (TypeScript) | أشمل كورس تقدر تبدأ به وتستكفي به لـTypeScript | مدفوع | [Udemy](https://www.udemy.com/course/understanding-typescript/?couponCode=24T6MT102824) |
| Maximilian Schwarzmüller (Angular) | أفضل وأشمل فيها على الاطلاق بشهادة الجميع لـAngular | مدفوع | [Udemy](https://www.udemy.com/course/the-complete-guide-to-angular-2) |
| Dhairya Joshi & Nirmal Joshi | الكورس ده اكتشفناه مؤخراً ومميز جداً، تقدر تفاضل بينه وبين كورس ماكس اللي موجود فوقه، ولكن الكورس ده مميز جداً حقيقي ويقدر يغنيك عن كورس Max بقوة | مدفوع | [Udemy](https://www.udemy.com/course/mastering-angular-new-interview-questions/) |
| Waleed Dev 1 | ده كورس Angular 17، اتفرج عليهم كلهم، وطبعاً نفس القناة هتلاقي عليها مواضيع تانية تخص الأنجولار إلقي عليها نظرة | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLgU7izgeR2lwwNRNY4fYQf3GZawV-EGnW) |
| Waleed Dev 2 | ده كورس Angular 17، اتفرج عليهم كلهم | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLgU7izgeR2lxCLqerQWZYBvv_0UTtPnWb) |
| Waleed Dev 3 | اللينك الأخير خاص بالجديد في Angular 19 | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLgU7izgeR2lxCHHDVE4Pa9KI7gJ5i83oN) |
| OctAcademy | الكورس ده كويس جداً وشامل إصدارات Angular من أول 18 لحد 20 | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLG6SdLSnBhdUvQwX8gj2VbspLUqsRUcSd) |
| Zoaib Khan | وده تطبيق Crash Course عليها بمشروع E-Commerce بسيط | مجاني | [YouTube](https://www.youtube.com/watch?v=RNr1QZM4A38) |
| Andrew Tyranowski | كمان فيه الكورس ده ظريف، عبارة عن تطبيق 30 مشروع، مش مشاريع كبيرة، ولكن هتساعدك تمكن نفسك منها وتمرن إيدك فيها بشكل كويس | مدفوع | [Udemy](https://www.udemy.com/course/30-days-of-angular/) |

### React

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Jonas Schmedtmann | أفضل وأشمل كورس ليها، مش هيخليك تحتاج تذاكر معاه كورسات تانية | مدفوع | [Udemy](https://www.udemy.com/course/the-ultimate-react-course) |
| codeZone | الكورس ده كويس، ولكنه هيحطك على أول الطريق مش أكتر، لإنه مش بنفس شمولية Jonas | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLQtNtS-WfRa9LbmD8ON7rWhn-AtKTGdkn) |
| FreeCodeCamp | الكورس ده صراحة مفاجأة بالنسبالي ليها، بتطبيق عملي على 5 مشاريع، صراحة ممتاز جداً | مجاني | [freeCodeCamp](https://www.freecodecamp.org/news/learn-react-2024/) |
| Shadow Coding | عايزك برضوا تلقي نظرة على القناة دي لباشمهندس مصطفي محمد عبد الله، موجود فيها شوية حاجات حلوة للـFront عموماً وكمان React بالتحديد | مجاني | [YouTube](https://www.youtube.com/@ShadowCoding1/playlists) |
| Bhrugen Patel | وده تطبيق عملي بReact والـ.NET | مدفوع | [Udemy](https://www.udemy.com/course/full-stack-react-bootcamp-with-net-api/) |

### Vue

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Elzero Web School 1 | متقسمين على كورسين، هتذاكر الإتنين، بس خلي بالك الكورس ده قديم نوعاً ما ولا نفضل الإعتماد عليه | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLDoPjvoNmBAxr5AqK3Yz4DWYKVSmIFziw) |
| Elzero Web School 2 | متقسمين على كورسين، هتذاكر الإتنين، بس خلي بالك الكورس ده قديم نوعاً ما ولا نفضل الإعتماد عليه | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLDoPjvoNmBAzDuaT7kEURZQbw9dQHepK9) |
| Maximilian Schwarzmüller | الكورس ده شارح VUE 2، ولكنه عامل سيكشن لـComposition API وهو VUE 3، لو عايز تتعلم VUE 2 تقدر تتعلم الكورس ده | مدفوع | [Udemy](https://www.udemy.com/course/vuejs-2-the-complete-guide/) |
| Danny Connell | الناس اللي شغاله بVUE 3 بتشتغل بـComposition API، الكورس دا شارح من الأول بـVUE 3 | مدفوع | [Udemy](https://www.udemy.com/course/vue-js-3-composition-api/) |
| Bhrugen Patel | وده مشروع عملي لـVUE 3 مع الـ.NET | مدفوع | [Udemy](https://www.udemy.com/course/vue-3-and-net-10-build-full-stack-real-world-app-2025/) |

> **مبروك** — كدا انت بقيت **Full Stack ASP.NET Developer**.
>
> تقدر تأجل جانب الـFrontend ككل وتتجه إنك تتعمق في التفاصيل القادمة في الـBackend.

## 19. Design Patterns

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Metigator | هتاخد كورس واحد من الكورسين دول، علشان تعرف إذاي تعمل Implement للـDesign Patterns بالـC#، علشان لسه هتذاكر الكورس اللي بعده | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL4n1Qos4Tb6STYkwXrOdYxj_dlGqzozZN) |
| Passionate Coders | هتاخد كورس واحد من الكورسين دول | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NTrqUAZM562JbR3ljX19JFR) |
| Mahmoud Youssef | أغلب كورسات Design Patterns بتشرح إزاي تطبق الباترن، لكن مش بتوضح إمتى تستخدمه، وده أكبر تحدي. الكورس ده بقى مميز لأنه هيجاوبك على السؤال ده ويخليك فاهم ومرتاح. كمان هيشرحلك كل Design Patterns بطريقة عملية واحترافية حقيقية، ومش فارقة لغة البرمجة اللي هيطبق بها، لإنك بالفعل عندك خلفية من الكورسات السابقة | مدفوع | [Udemy](https://www.udemy.com/course/ultimate-design-patterns/) |
| Refactoring Guru | الموقع ده هيساعدك تتعلم Design Patterns وRefactoring بشكل حلو ومبسط جداً | مجاني | [Refactoring Guru](https://refactoring.guru/) |

## 20. Clean Architecture

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Coding-Future | وهنا شرح ليها مع مشروع كامل بالعربي | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLPZvv4Sjz6uECy67jbHG7QtM2nCylp4YR) |
| Milan Jovanović | الـPlaylist دي بأفكار وتطبيقات مختلفة | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLYpjLpq5ZDGstQ5afRz-34o_0dexr1RGa) |

## 21. Vertical Slice Architecture

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Milan Jovanović 1 | الأول شرح ليها | مجاني | [YouTube](https://www.youtube.com/watch?v=dQdXHRkePr8) |
| Milan Jovanović 2 | التاني عن الفروقات بينها وبين الـClean Architecture، وإمتى تستخدم كل واحد فيهم، وكمان اذاي ندمج الإتنين مع بعض | مجاني | [YouTube](https://www.youtube.com/watch?v=Az4Z0HJYl-U) |
| Code Maze | هتلاقي في الـPlaylist دي توضيح لأشهر الـArchitectures في الـ.NET زي الـVertical Slice – Onion – Clean – Event Driven، يهمني تلقي عليهم نظرة | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLkOmPTFOxKBo_uI0AfU2S1J6Tx5R3J08J) |

## 22. Docker

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Julio Casal | أفضل كورس تبدأ به كـ.NET Developer، أبدأ به وبعدين كمل من الكورسات اللي بعده لو عايز تتعمق | مجاني | [YouTube](https://www.youtube.com/watch?v=cWMztQwIQNs) |
| Codograghia | الكورس شارح Docker ككل، يعني فيه حاجات ممكن تكون ما تهمكش كـ.NET Developer، ولكن لو حابب تفهم وتتعمق فيها الكورس ده مناسب جداً ليك | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ) |
| Ahmed Elfakharany | الكورس ده رائع كذلك وشارح بعض التفاصيل اللي مش موجودة في كورس Codographia | مدفوع | [Udemy](https://www.udemy.com/course/docker-from-zero-to-hero-arabic/) |

## 23. SignalR

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Raw Coding | كورس هياخدك من الصفر ويشرحلك كل تفصيلة فيها | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLOeFnOV9YBa7nzzuXnThdfsyY06AuCP5V) |
| Milan Jovanović 1 | أفضل 3 مصادر هيعلموك بتطبيقات عملية مختلفة من Chat App لـStock Market | مجاني | [YouTube](https://www.youtube.com/watch?v=Oiepl-LLfIs) |
| Milan Jovanović 2 | أفضل 3 مصادر هيعلموك بتطبيقات عملية مختلفة من Chat App لـStock Market | مجاني | [YouTube](https://www.youtube.com/watch?v=DTfqqe7NgMQ) |
| Milan Jovanović 3 | أفضل 3 مصادر هيعلموك بتطبيقات عملية مختلفة من Chat App لـStock Market | مجاني | [YouTube](https://www.youtube.com/watch?v=A7eO2QpTqoE) |
| Ahmed Mohamady | وكمان فيه الكورس ده بالعربي | مجاني | [Udemy](https://www.udemy.com/course/realtime-application-with-signalr-arabic/) |

## 24. Cloud: Azure / AWS / GCP

### Azure

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Cloud with Moe 1 | هتذاكر أي كورس من الكورسات دي، الإتنين ممتازين جداً، اختار اللي ترتاحله، والإتنين هيأهلوك لمستوى ممتاز، سواء باشمهندس محمد خالد أو باشمهندس محمد فاروق، الإتنين ممتازين | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLczK3J2J4clmeh328CC13dJrcALcSFZFb) |
| Cloud with Moe 2 | هتذاكر أي كورس من الكورسات دي، الإتنين ممتازين جداً | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLczK3J2J4cllPvlmb8p6bl01KVNWVO-G4) |
| The Cloud Warrior 1 | — | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLWrQ4RB52oUogSoGe7ZLSuBcLFmwdpgQo) |
| The Cloud Warrior 2 | — | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLWrQ4RB52oUonRFybNC3qleCuNTfUGk5t) |

### AWS

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| CloudKode | هتاخد كورس واحد منهم، الإتنين كويسين جداً، سواء باشمهندس محمد رزق أو باشمهندس رفيق سليمان، الإتنين كذلك ممتازين | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLZmPGUyBFvUqo76bXGnXq9EofsaV2d8K5) |
| Cloud Simplified | هتاخد كورس واحد منهم، الإتنين كويسين جداً | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLJZLxa-J0VZSEVmKS8HQQoi09yB6IHigK) |

### GCP

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Mazen Bassiouny | كورس ممتاز بشهادة الكثير من باشمهندس مازن بسيوني | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLUMFBjy3l_-p4DMPYHsdzr_Jeu85uc0Bl) |

## 25. DDD

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Codewrinkles 1 | خيار مجاني، وكمان تقدر تطبق مشروع كويس | مجاني | [YouTube](https://www.youtube.com/watch?v=kLLsVT_53bw) |
| Codewrinkles 2 | خيار مجاني، وكمان تقدر تطبق مشروع كويس | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL2E-vlKoo_v2AM3Bw_lfVZE_iLW-YS0sE) |
| Passionate Coders | كورس ممتاز ولكنه غير مكتمل، إن شاء الله باشمهندس محمد المهدي ينهيه الفترة الجاية | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLsV97AQt78NRTGAcWZdid9kS7vsXwL0x3) |
| Pluralsight 1 | أفضل كورس هيوفر عليك وقت كبير بدل ما تضيعه في كورسات تانية بدون منازع | مدفوع | [Pluralsight](https://www.pluralsight.com/courses/fundamentals-domain-driven-design) |
| Pluralsight 2 | أفضل كورس هيوفر عليك وقت كبير بدل ما تضيعه في كورسات تانية بدون منازع | مدفوع | [Pluralsight](https://www.pluralsight.com/courses/domain-driven-design-in-practice) |

## 26. TDD

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Mohamad Lawand | بما اننا اطلعنا على الـUnit Testing قبل كدا مع باشمهندس عصام وباشمهندس محمد المهدي، وأكيد اخدتها في الكورسات اللي بعدها، جه الوقت إنك تطبقه بالـArchitecture | مجاني | [YouTube](https://www.youtube.com/watch?v=7YghGdGE7d0) |

## 27. NoSQL & SQL Databases

### MongoDB

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Mohamed R Abdallah | الكورس ده هيحطك على أول الطريق بالنسبة ليها | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLd6o9p13Lc5387FWk_GXU0Rh5AhrBGod5) |
| Maximilian Schwarzmüller | وده الكورس الشامل ليها اللي هيخليك متمكن منها بشكل إحترافي | مدفوع | [Udemy](https://www.udemy.com/course/mongodb-the-complete-developers-guide/) |
| Mohamad Lawand | وهنا تبدأ تطبقها مع الـ.NET | مجاني | [YouTube](https://www.youtube.com/watch?v=7NN6xR_Pfx4&ab_channel=MohamadLawand) |

### PostgreSQL

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| freeCodeCamp | الـPostgreSQL هي Database من الأكثر طلباً حالياً، وده كورس كويس جداً ليها | مجاني | [YouTube](https://www.youtube.com/watch?v=SpfIwlAYaKk) |
| ZetBit | وهنا اذاي تعمل معاها Integration من الـASP.NET | مجاني | [YouTube](https://www.youtube.com/watch?v=z7G6HV7WWz0) |

### MySQL

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Bro Code | ده كورس كويس جداً ليها | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLZPZq0r_RZOMskz6MdsMOgxzheIyjo-BZ) |
| ZetBit | وهنا اذاي تعمل معاها Integration من الـASP.NET | مجاني | [YouTube](https://www.youtube.com/watch?v=W8Rjt54GBuo) |

### Redis

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Net Ninja | الأول شرح أفضل | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL4cUxeGkcC9h3V2eqhi8rRdIDJshP-b4P) |
| Mohamad Lawand | والتاني تطبيق عملي عليها مع الـ.NET | مجاني | [YouTube](https://www.youtube.com/watch?v=6HZVu3kGOrg) |
| Ahmed Al Wakeel | لكني أرشح بشدة الكورس ده لإنه شامل كل شيء هتحتاجه مع الدوت نت وكمان بالعربي | مدفوع | [Udemy](https://www.udemy.com/course/mastering-redis-with-net6) |

---

## 28. Web API Architectural Styles

### GraphQL

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| GraphQL First | الكورس الأول مبتدئ | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLZmfj7vJb0aGyyDkr68wCBPXxYPb_-ibv) |
| GraphQL Second | والتاني Crash Course كويس جداً ليها | مجاني | [YouTube](https://www.youtube.com/watch?v=HuN94qNwQmM&t=439s&ab_channel=LesJackson) |

### SOAP

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| SOAP | وده كورس اساسيات كويس لـSOAP Service | مجاني | [YouTube](https://www.youtube.com/playlist?list=PL9lzMEbdolKi6MHPS3cm6wmqhAsSUH7wL) |

### gRPC

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| gRPC | ده Crash Course مبدأي لكنه مش احترافي لـgRPC Service، التعمق فيها هييجي مع كورسات الـMicroservices | مجاني | [YouTube](https://www.youtube.com/watch?v=Rqz9XiSqH3E&ab_channel=LesJackson) |

## 29. Message Brokers

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| RabbitMQ First | الكورس الأول شارح نظري اكتر بحيث تفهم الفكرة منه، بعدها ده شرح سريع بمثال | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLZd2bo_SbAm9uJ2J5ryEOZV7ojLwGkATc) |
| RabbitMQ Second | الكورس الأول شارح نظري اكتر بحيث تفهم الفكرة منه، بعدها ده شرح سريع بمثال | مجاني | [YouTube](https://www.youtube.com/watch?v=eEipVEq8F1k&ab_channel=MohamadLawand) |
| RabbitMQ (كامل) | وتقدر تعتمد على ده اعتماد كلي ليها وتتجاهل الاتنين اللي فوق | مدفوع | [Udemy](https://www.udemy.com/course/rabbitmq-with-net-6-from-zero-to-hero/) |
| Kafka | ده كورس Kafka للمبتدئ | مدفوع | [Udemy](https://www.udemy.com/course/apache-kafka/) |

## 30. Kubernetes

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Codograghia | واحد من الكورسات الممتازة جداً بالعربي ليها | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhDCHijCrMO5F-oHg52rRBpl) |
| Ahmed Elfakharany | ولكن فيه الكورس المميز ده كذلك بالعربي لباشمهندس أحمد الفخراني | مدفوع | [Udemy](https://www.udemy.com/course/kubernetes-from-beginner-to-master-arabic/) |
| Stephen Grider | كورس جامع لـDocker وKubernetes هيفهمك كافة التفاصيل مع بعض | مدفوع | [Udemy](https://www.udemy.com/course/docker-and-kubernetes-the-complete-guide) |

## 31. Terraform

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Codograghia | هتذاكر كورس من الإتنين، فإنت اختار المناسب ليك، الإتنين كويس | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLX1bW_GeBRhBIT9-Nyt4_osatqokaN8ae) |
| CloudKode | هتذاكر كورس من الإتنين، فإنت اختار المناسب ليك، الإتنين كويس | مجاني | [YouTube](https://www.youtube.com/watch?v=Op5jZTQaUgo) |

## 32. Microservices

> الـTopic ده متقدم جداً ومش بيتم تطبيقه في كل الشركات، وصعب تستوعبه بسهولة ومشاكله كتيرة جداً، لازم تكون خبرة الأول ومريت بالـArchitectures مختلفة، بلاش تبقي بتسبق الواقع، وأي شركة بتطلبه وانت Junior اعرف انها شركة مش بتفهم.

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Harsha Vardhan | أنا بشوفه أبسط وأفضل كورس تبدأ بيه في عالم الـMicroservices | مدفوع | [Udemy](https://www.udemy.com/course/dot-net-microservices-ecommerce-project-azure-devops-kubernetes-aks) |
| Les Jackson | واحد من الكورسات المميزة جداً اللي بيغطي تفاصيل كتير وبشكل مجاني تماماً | مجاني | [YouTube](https://www.youtube.com/watch?v=DgVjEo3OGBI) |
| Mehmet Ozkaya | كورس متقدم متطبق فيه تقريباً كل المفاهيم الـAdvanced اللي اتعلمتها، بس متقدم جداً، فده يكون أخر مرحلة ليك يعتبر | مدفوع | [Udemy](https://www.udemy.com/course/microservices-architecture-and-implementation-on-dotnet/) |

## 33. Elasticsearch

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| FreeCodeCamp | الأول كورس كامل ليها | مجاني | [YouTube](https://www.youtube.com/watch?v=a4HBKEda_F8&t) |
| Mohamed Lawand | والتاني تطبيق ليها مع الـ.NET | مجاني | [YouTube](https://www.youtube.com/watch?v=FTqN7pB5DXM) |

## 34. Topics أخرى

### Integration Testing

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Integration Testing | أفضل كورس لـIntegration Testing مع الASP.NET | مدفوع | [Udemy](https://www.udemy.com/course/aspnetcore-integration-testing-with-cicd-githubactions-azurewebapp/) |

### GitHub Actions

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| GitHub Actions | الكورس ده محترم جداً لباشمهندس أحمد الفخراني | مجاني | [YouTube](https://www.youtube.com/watch?v=7gJFHjXscr8) |

### Jenkins

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Jenkins | الكورس ده ممتاز جداً وشرح باشمهندس مصطفي مجدي كذلك رائع ومنظم جداً | مجاني | [YouTube](https://youtu.be/CdMjaoeZ5EY) |

## 35. WPF & WinForm

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| WPF Course | الـWPF من الـTechnology اللي بتساعدك تبني UI احترافي لـDesktop Applications بالـ.NET، ولكنها مش أساسية، بس ممكن بعض الشركات بتطلبها لإنها بتبني Desktop apps | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLrW43fNmjaQVYF4zgsD0oL9Iv6u23PI6M) |
| WPF Designs | — | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLvA3V2O0S6Rhyt6KY1pZOl1mS0bdE3sFI) |
| WinForm | هتلاقي هنا مشاريع WinForm حلوة لو محتاج تذاكرها، التطبيق ده وحده كفيل يخليك تتمكن منها جداً، وفيه مشاريع تانية مش موجودة في نفس الـPlaylist كذلك | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLX5hCViO2ncTAUKzUa6Taa--YopUdUvIB) |

> تقريباً كدا أحنا غطينا كل الافكار الممكنة بكل المستويات سواء مبتديء او متوسط او حتى متقدم، وتقدر تعتمد على المرجع ده وتستعين بيه في أي حاجة انت عايز تتعلمها في تراك الـASP.NET Core عموماً. فيه بعض الحاجات اللي مكنتش قادر احطها فوق او في ترتيب معين، ولكني هحطها تحت بشكل عشوائي ووصف خاص لكل حاجة فيها، لأني مش هقدر اديها حقها ولا أقدر اصنفها، وفي نفس الوقت أنا ما اقدرش اشتتك بمصادر ومصطلحات كتير، فبنحاول على قد ما نقدر نديك كل اللي نعرفه بدون ما تتوه أو تشتت.

## 36. Docs & Trainings

| المصدر | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Docs | ميكروسوفت عاملة Documentation محترمة صراحة للـASP.NET Core ومقروءة للناس اللي بتحب تقرأ | مجاني | [Microsoft Docs](https://learn.microsoft.com/en-us/aspnet/core/?view=aspnetcore-9.0) |
| Trainings | Training Paths لحاجات كتير، هسيبلك Filter جاهز على ASP.NET | مجاني | [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/?products=aspnet-core) |

## 37. قنوات يوتيوب

| القناة | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Eqraa Tech | باشمهندس محمود يوسف مؤسس موقع إقرأ تك المميز، لازم تحفظه عندك، وقناته على اليوتيوب بيشرح فيها مواضيع متنوعة ولسه بيزيد، لازم تزورها | مجاني - مدفوع | [YouTube](https://www.youtube.com/@mahyoussef/playlists) / [الموقع](https://eqraatech.com/) |
| FreeCodeCamp | موقع الواحد يتمنى انه يكون في Community مبرمجين عرب بالشكل ده، حاجة مبهجة جداً، الكورسات اللي على المنصة دي في مختلف التخصصات بدون مقابل | مجاني | [FreeCodeCamp](https://www.freecodecamp.org/) |
| Dometrain | لو ذكرنا أي كورس فوق وعايز كورس قوي يجيب معاك من الاخر فيها، لو لقيته على المنصة دي وتقدر تشتريه اشتريه واعتمده، لإنها منصة فيها متخصصين في مجالات الـ.NET بس، كورساتهم للأسف غالية جداً، ولكن لو تقدر تاخدها انصحك وبشدة، جربت من عندهم كورس Clean Code وكانت تجربة موفقة وقوية جداً | مدفوع | [Dometrain](https://dometrain.com/courses/) |
| Pluralsight | منصة تمتلك كورسات مميزة في مختلف المجالات، ولكن عليها أيضاً مجموعة متنوعة من كورسات الـASP.NET Core اللي منها مش موجود على منصات تانية | مدفوع | [Pluralsight](https://www.pluralsight.com/paths/aspnet-core-6) |
| ByteByteGo | عايز تعرف أو تفهم أي Technology اذاي بتشتغل أو ايه فايدتها بشكل بسيط قبل ما تبدأ بمذاكرتها بشكل عملي! القناة دي هتوضحلك أشهر الـTechnologies اللي ذكرناها بشكل فوق ممتاز قبل ما تبدأ بمقدمة ورسومات توضيحية، ولو اعتمدت شروحاته هتعرف تتكلم في الانترفيوهات كويس أوي | مجاني | [YouTube](https://www.youtube.com/@ByteByteGo/playlists) |
| درة الاكواد لابن حماد | مينفعش تبقي ASP.NET Developer وبتشتغل بLINQ وما تتفرجش على الـPlaylist دي لباشمهندس محمد حماد وتفهم هي بتشتغل اذاي، يعني ايه Functional Programming من عملاق في المجال زيه، وحالياً بينزل محتوى متقدم عن الـAI للمهتم | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLpbZuj8hP-I6F-Zj1Ay8nQ1rMnmFnlK2f) |
| Arabic Competitive Programming | قناة مهمة للبرمجة التنافسية بالعربي | مجاني | [YouTube](https://www.youtube.com/@ArabicCompetitiveProgramming/playlists) |
| CSkilled Academy | دكتور مصطفي سعد قيمة وقامة كبيرة، لو سألتني ليه لازم هقولك شرح وقبول ومادة علمية ودينية، في القناة محتاجة واحدة حابب يحفر في المجال هتلاقي حفرة هناك تفتح معاك كهف، كمان عامل مجموعة كورسات مدفوعة لـDS & Algorithms ممتازة بالـC++ أو Python | مجاني - مدفوع | [YouTube](https://www.youtube.com/@ArabicCompetitiveProgramming/playlists) / [Udemy](https://www.udemy.com/user/mostafasaadibrahim/) |
| Hussein Nasser (YouTube & Udemy) | لو عايز تبقي عملاق في الـBackend لازم ييجي عليك وقت في المستقبل، والقناة دي تبقي بيتك من واحد من عمالقة الـBackend باشمهندس حسين ناصر، وكمان عامل كورسات قوية على Udemy يفضل تلقي عليها نظرة | مجاني - مدفوع | [YouTube](https://www.youtube.com/@hnasr/playlists) / [Udemy](https://www.udemy.com/user/hussein-nasser-7/) |
| Ahmed Elemam | ذي ما قال كدا، صاحب محتوى يستهدف ولاد الحلال، لما ببقي تعبان من المذاكرة العمل والقعدة قدام اللاب بدخل على قناته اسمعلي بودكاست من عنده، مناقشات ممتازة وشرح ممتاز لمفاهيم لازم تعرفها وضيوف قيمة كبيرة في المجال عموماً | مجاني | [YouTube](https://www.youtube.com/@ahmdelemam/playlists) |
| Abdallah Hemdan | باشمهندس عبدالله حمدان شارح في الـPlaylist دي أفكار للـFrontend Performance اللي هتفيد أي شخص بيشتغل Full-Stack، وشرحه فوق الممتاز حقيقي | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLH_t3aTgqQcAFpAc58kJ4QLIn9y_I9zP1) |
| Mohamed Elsherif | بابا المجال، لازم تفهم منه ونصايحه، 14 سنة في شركات FAANG يبقي لازم تسمعله، وكل الناس اللي بيستضيفها بيجيب عمالقة معاه في مختلف المجالات، أنا عرفت ناس كتير من خلاله، منهم باشمهندس حسين ناصر، اشتريت أول كتاب بسببه، كلامه فرق معايا جداً، وليه بودكاست 5 ساعات مع باشمهندس اسلام محفوظ لازم تسمعه | مجاني | [YouTube](https://www.youtube.com/@bashmohandes/playlists) / [Podcast](https://www.youtube.com/watch?v=6xMzJS0AuJ0) |
| Yehia Tech | لو قولت عايز Byte Byte Go بالعربي يبقي باشمهندس يحيى العربي، طريقة مميزة و Quality عالي يخليك مبسوط وانت بتتفرج على فيديوهاته الممتازة، وخصوصاً كمان بودكاست كلام في البرمجة اللي بيستضيف فيه مهندسين في مختلف المجالات | مجاني | [YouTube](https://www.youtube.com/@yehiatech/playlists) |
| Codezilla | — | مجاني | [YouTube](https://www.youtube.com/@Codezilla/videos) |
| CodeCast | باشمهندس اسلام محفوظ بيقدم محتوى مختلف وهيفيدك جداً عن تطورات الذكاء الاصطناعي اللي بتحصل ونصايح للمبرمجين مش هتلاقيها في أي مكان لازم تتابعه، وكمان عامل قناة شاملة Podcasts بشكل منفصل | مجاني | [YouTube](https://www.youtube.com/@codezillacodecast/videos) |
| Nader Medhat | باشمهندس نادر مدحت من اكتر الناس اللي بشوفها بتتكلم عن الـDistributed Systems بالعربي، فأنصحك تشوف قناته جداً | مجاني | [YouTube](https://www.youtube.com/@naderelagrody/playlists) |
| Bosla Online | باشمهندس أحمد عمر عامل Playlist كويسة غير مكتملة بعد عن التحول من الـNET Framework لـNET Core ومواضيع أخرى في عالم الـNET | مجاني | [YouTube](https://www.youtube.com/@bosladev/playlists) |
| Go Cloud Architects | كنز مجاني بالكامل لكل الـCloud Platforms وكل ما يتعلق بالـCloud حرفياً، لو عايز تدخل عالم الـCloud هتكون مدخل كويس لو المصادر اللي فوق مش كافية | مجاني | [YouTube](https://www.youtube.com/@GoCloudArchitects/playlists) |
| Gui Ferreira | هتلاقي مع Gui محتوى كتير مميز عن الـClean Code وعن الـBest Practices في الـDevelopment، هيبسطلك مفاهيم معقدة وأمثلة واقعية في حالات كتير، بداية معرفتي بيه من خلال كورس Clean Code على Dometrain وحقيقي فاق توقعاتي من شموليته | مجاني | [YouTube](https://www.youtube.com/@gui.ferreira/videos) |
| IAmTimCorey | واحدة من أقوى القنوات في الـC# والـNET بشكل عام، مش مقتصره فقط على الـASP.NET، هتلاقي عنده محتوى من أيام الـNET Framework، قناة قوية لازم تكون من ضمن إهتماماتك وتطلع عليها هتستفيد منها كتير جداً فوق ما تتخيل | مجاني | [YouTube](https://www.youtube.com/@IAmTimCorey/featured) |
| Zoran on C# | محتوى متقدم متعمق عن الـC# وإهتمام بالـData Structure والـArchitectures والـDesign Patterns والـOOP، بيميل دايماً لأفكار عميقة وبناء الفكرة من الأساس، وبيناقش فوائد ومساوئ كل طريقة وأسلوب، وإذاي وإمتى تستخدم كل حاجة مش إذاي تطبقها. أنا بشوفها واحدة من القنوات اللي تغير طريقة تفكيرك وتخليك مهندس برمجيات أو مطور NET محترف | مجاني | [YouTube](https://www.youtube.com/@zoran-horvat/featured) |
| Nick Chapsas | عايز كل الجديد في الـNET؟ تابع Nick، أفكار مختلفة في تحسين الأداء و Tips & Tricks وإستخدام أحدث الـFeatures وتجنب المساوئ اللي ممكن ترتكبها في حق الـSoftware بتاعك في المستقبل أو في الوقت الحالي، وبالمناسبة هو مؤسس Dometrain | مجاني | [YouTube](https://www.youtube.com/@nickchapsas/featured) |
| Felipe Gavilan | ناس كتير ما تعرفش Felipe، جربتله كورس من قبل على Udemy ما عجبنيش، ولكنه بقاله فترة قناة اليوتيوب الخاصة بيه ملفتة، بيشرح أفكار مختلفة بشكل سريع هتفرق معاك جداً، وكمان بيشرح Tips & Tricks في Shorts بتخليني اتعلم بسهولة وانا ماسك موبايلي عادي، وده اللي مخلي حابب قناته صراحة | مجاني | [YouTube](https://www.youtube.com/@gavilanch3803/featured) |
| Data Structure & Algorithms (Playlist) | الـPlaylist دي فيها مواضيع كتير جداً ومتنوعة عن الـData Structures & Algorithms، ننصحك تشوفها مع الوقت | مجاني | [YouTube](https://www.youtube.com/playlist?list=PLtuj2vvYuJfX9ckZ1XAuOCjZq4lVW2ULS) |
| Data Structure & Algorithms (C#) | لأي حد عايز كورس قوي ومتعمق بالـC# لـData Structures & Algorithms، فالكورس ده أفضل شيء بالنسبالك، لأنه متعمق وقوي بالـC# ودي اللغة اللي بتشتغل بها | مدفوع | [Udemy](https://www.udemy.com/course/data-structures-and-algorithms-in-depth-using-c-sharp/) |

## 38. الكتب

> أهم وأشهر الكتب اللي عمالقة المجال بينصحوا بيها.

### Goal Kicker

| الكتاب | الوصف | التكلفة | الرابط |
|--------|-------|---------|--------|
| Goal Kicker | الموقع ده عليه مجموعة من الكتب القيمة جداً ومجانية بالكامل في اغلب الـTopics المذكورة فوق وتراكات تانية كمان، وهو كنز حقيقي، بس خلي بالك علشان فيه مصادر عليه قديمة نوعاً ما وحالياً حصلها تحديثات كبيرة فممكن مذاكرتك ليها تكون تضييع وقت | مجاني | [Goal Kicker](https://books.goalkicker.com/) |

> الكتب التالية هنقسمهم على Categories مختلفة وبموجز بسيط عن كل كتاب.

### Object-Oriented & Design Principles

| الكتاب | الوصف | الرابط |
|--------|-------|--------|
| Head First Object-Oriented Analysis and Design | بيعلمك إزاي تحوّل الـrequirements لكائنات (Objects) وتوزع المسؤوليات بشكل صح، علشان تقدر توصل لنموذج Object-Oriented منظم | [O'Reilly](https://www.oreilly.com/library/view/head-first-object-oriented/0596008678/) |
| The Object-Oriented Thought Process | بيركّز على التفكير بأسلوب OOP بشكل نظري وعميق | [O'Reilly](https://www.oreilly.com/library/view/the-object-oriented-thought/9780135182130/) |
| Head First Design Patterns | بيسهّل عليك فهم الـPatterns وإزاي تستخدمها صح | [O'Reilly](https://www.oreilly.com/library/view/head-first-design/9781492077992/) |
| Clean Code | بيوضحلك إزاي تكتب كود نظيف وسهل يتفهم وسهل صيانته | [O'Reilly](https://www.oreilly.com/library/view/clean-code-a/9780136083238/) |
| Refactoring | بيعلمك إزاي تحسّن الكود تدريجيًا | [O'Reilly](https://www.oreilly.com/library/view/refactoring-improving-the/9780134757681/) |
| Refactoring with C# | نسخة عملية لـRefactoring لكن مركّزة على C# وأحدث الأساليب والـTools والـTechnologies، وإذاي تستخدم كمان الـAI في ده | [O'Reilly](https://www.oreilly.com/library/view/refactoring-with-c/9781835089989/) |
| Dependency Injection Principles, Practices, and Patterns | بيوضحلك إزاي تفصل الـdependencies وتخلي الكود مرن. **ملحوظة:** فيه نسختين من الكتاب ده، واحدة قديمة من 2008 والنسخة دي، إعتمد النسخة دي لإنها الأحدث واسلوبها أفضل ومواكبة تغيرات كتير | [O'Reilly](https://www.oreilly.com/library/view/dependency-injection-principles/9781617294730/) |
| Working Effectively with Legacy Code | مهم جدًا لأي مطور بيتعامل مع مشاريع قديمة أو معقدة | [O'Reilly](https://www.oreilly.com/library/view/working-effectively-with/0131177052/) |
| Clean Architecture | بيوضح إزاي تبني Architecture نظيفة تدعم التطوير المستقبلي وتلبي كل الإحتياجات | [O'Reilly](https://www.oreilly.com/library/view/clean-architecture-a/9780134494272/) |
| Agile Principles, Patterns, and Practices in C# | بيعلمك تدمج Agile مع الكود العملي | [O'Reilly](https://www.oreilly.com/library/view/agile-principles-patterns/0131857258/) |
| Domain Driven Design (DDD): Tackling Complexity in the Heart of Software | مهم لبناء أنظمة معقدة متوافقة مع الـBusiness | [O'Reilly](https://www.oreilly.com/library/view/domain-driven-design-tackling/0321125215/) |
| Patterns of Enterprise Application Architecture | مرجع لتصميم تطبيقات كبيرة وقابلة للتوسيع | [O'Reilly](https://www.oreilly.com/library/view/patterns-of-enterprise/0321127420/) |

### C# & .NET Development

| الكتاب | الوصف | الرابط |
|--------|-------|--------|
| C# 12 in a Nutshell | مرجع سريع وحديث للغة C# | [O'Reilly](https://www.oreilly.com/library/view/c-12-in/9781098147433/) |
| Pro C# 10 with .NET 6 | مثالي للمطورين اللي عايزين يدخلوا في العمق | [Springer](https://link.springer.com/book/10.1007/978-1-4842-7869-7) |
| C# in Depth, 4th Edition | بيعلمك تفاصيل دقيقة تخلي فهمك للغة أقوى | [O'Reilly](https://www.oreilly.com/library/view/c-in-depth/9781617294532/) |
| C# 13 and NET 9 Modern Cross-Platform Development Fundamentals | أحدث إصدار لتعلم بناء تطبيقات حديثة وCross-Platform. **ملحوظة:** الكتاب ده بيتحدث كل سنة، ونزل منه وقت نزول المرجع ده نسخة أحدث Preorder، فتأكد إنك معاك آخر نسخة منه وهي C# 14 and .NET 10 | [O'Reilly](https://www.oreilly.com/library/view/c-13-and/9781835881224/) |
| Real World Web Development with NET 9 | عملي جدًا لتطوير مواقع وتطبيقات ويب حقيقية | [O'Reilly](https://www.oreilly.com/library/view/real-world-web-development/9781835880388/) |
| Pro Microservices in .NET 10 | بيعلمك تبني Microservices scalable باستخدام NET | [Springer](https://link.springer.com/book/9798868820489) |
| Architecting ASP.NET Core Applications | بيوضحلك إزاي تبني ASP.NET Core apps معماريًا بشكل منظم | [O'Reilly](https://www.oreilly.com/library/view/architecting-asp-net-core/9781805123385/) |
| Software Architecture with C# 12 and .NET 8 | بيربط الـconcepts المعمارية بالتطبيق العملي في C#، وبالمناسبة الكتاب ده واخد شهرة كبيرة الفترة الأخيرة جداً وترشيحات من مهندسين كتير | [O'Reilly](https://www.oreilly.com/library/view/software-architecture-with/9781805127659/) |
| Parallel Programming with C# and .NET | أساسيات البرمجة المتوازية في C# ومرجع متقدم في parallelism | [Springer](https://link.springer.com/book/10.1007/979-8-8688-0488-5) |
| Concurrency in C# Cookbook | حلول عملية جاهزة لأي مشكلة Concurrency | [O'Reilly](https://www.oreilly.com/library/view/concurrency-in-c/9781492054498/) |
| Advanced ASP.NET Core 8 Security | بيوضحلك أهم التفاصيل اللي تبني من خلالها تطبيقات آمنة، وإيه الـTechnologies اللي تستخدمها وتساعدك في الـSecurity | [Springer](https://link.springer.com/book/10.1007/979-8-8688-0494-6) |

### Algorithms & Data Structures

| الكتاب | الوصف | الرابط |
|--------|-------|--------|
| Grokking Algorithms, 2nd Edition | ممتاز للمبتدئين لفهم الأساسيات | [O'Reilly](https://www.oreilly.com/library/view/grokking-algorithms-second/9781633438538/) |
| Introduction to Algorithms, 4th Edition | المرجع الأكاديمي الأكثر اعتمادًا | [Printrado](https://printrado.com/product/introduction-to-algorithms/) |
| Algorithms Unplugged | بيبسط المفاهيم النظرية | [Springer](https://link.springer.com/book/10.1007/978-3-642-15328-0) |

### Databases & Data Systems

| الكتاب | الوصف | الرابط |
|--------|-------|--------|
| T-SQL Fundamentals, 4th Edition | مناسب لأي مطور يبدأ مع SQL Server | [O'Reilly](https://www.oreilly.com/library/view/t-sql-fundamentals-4th/9780138101930/) |
| Pro SQL Server 2016 Internals, 2nd Edition | بيغوص جوه SQL Server للتعمق والتحسن | [Springer](https://link.springer.com/book/10.1007/978-1-4842-1964-5) |
| Designing Data-Intensive Applications | مرجع أساسي لأي حد بيشتغل مع Big Data. **ملحوظة:** الكتاب ده هينزل منه نسخة أحدث في 2026، وده وقت نزول الإصدار الحالي من المرجع، وهي حالياً Early Release، فلو هتبدأ تقرأه تتأكد إنك معاك أحدث نسخة نزلت وقتها | [O'Reilly](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) |
| NoSQL Distilled | بيوضح إمتى تختار NoSQL وإزاي | [O'Reilly](https://www.oreilly.com/library/view/nosql-distilled-a/9780133036138/) |

---

## خاتمة

بالتوفيق للجميع.

- حاولنا انا وباشمهندس عبد الرحمن انه يكون الملف ده مرجع قوي لأي حد عايز يبدأ في تراك الـASP.NET Core عموماً.
- المصادر الأخيرة اللي اتذكرت دي مفيش ترتيب فيها وكلها ممتازة ومهمة، وباشمهندسين كلهم محترمين ومشكورين على اللي بيقدموه سواء كان بصورة مدفوعة وخاصة مجانية، المرجع هنحاول نحدثه بإستمرار، ولو فيه جديد تقدر تعمل Save للـPost عندك وهنحدثه بإستمرار في حال تواجد أي كورسات مميزة جديدة أو تكنولوجيا جديدة ظهرت، نتمنى انه يعود بالخير والنفع على الجميع، ولازم تحيط نفسك بكل شيء وتابع كل اللي ذكرناهم فوق على LinkedIn واشترك في كل الـYouTube Channels بتاعتهم علشان تبقي متابع أول بأول كل جديد، كمان فيه حاجات ممكن تبقي محتاج تذاكرها بعدين ممكن تلاقيها مشروحة في أي قناة من اللي رشحنا Topic معين فيها، وده هيساعدك في الوصول للمحتاجه بشكل اسرع وافضل.
- حابب أشكر كذلك باشمهندس محمد نبيل اللي ساعدنا في آخر اصدار من المرجع ده علشان نطلعه بصورة أحسن، له جزيل الشكر بالتأكيد مننا قبلكم.
- تقدر كمان تنضم لجروب التليجرام الخاص بينا [من هنا](https://t.me/Programming_Teacher)، تقدر تسأل سؤال عام أو سؤال عن الـNET وهتلاقي نصايح للـCV والـInterview وتحسينات وإضافات مستمرة بإذن الله، ولكن يشترط لقبول دخولك يكون اسمك اسم حقيقي مش مجرد حرف أو إسم مستعار وإلا مش هنقدر نقبلك للدخول للـCommunity.
- تقدر تتابع باشمهندس [محمود صالح من هنا](https://www.linkedin.com/in/mah-s-elgendy/).
- تقدر تتابع باشمهندس [عبد الرحمن محمد من هنا](https://www.linkedin.com/in/abdelrahman-mohamed14/).

**لا تنسونا من صالح دعائكم — دمتم موفقين**
