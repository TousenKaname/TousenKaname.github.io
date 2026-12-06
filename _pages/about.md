---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Guoan Wang is a Ph.D. student in the Department of Industrial and Systems Engineering at <a href='https://newbrunswick.rutgers.edu/'>Rutgers University&ndash;New Brunswick</a>, where he is advised by Dr. <a href='https://rutgers-ninc-lab.github.io/FengLiu/'>Feng Liu</a> and co-advised by Dr. <a href='https://sites.rutgers.edu/neurological-surgery/people/hai-sun-md-phd/'>Hai Sun</a>. He began his doctoral studies in the Department of Systems Engineering at <a href='https://www.stevens.edu/'>Stevens Institute of Technology</a> before transferring to Rutgers. He earned his M.Eng. in Computer Technology from <a href='https://english.ecnu.edu.cn/'>East China Normal University</a> under the guidance of Dr. <a href='https://faculty.ecnu.edu.cn/_s16/cl2_6128/main.psp'>Lei Chen</a>, and his B.Eng. in Network Engineering (with a minor in Public Utilities Management) from <a href='https://www.tiangong.edu.cn/main.htm'>Tianjin Polytechnic University</a>. During his master's studies, he spent a year as a research intern with the <a href='https://github.com/uni-medical'>GMAI</a> team at <a href='https://www.shlab.org.cn'>Shanghai Artificial Intelligence Laboratory</a>, working closely with Dr. <a href='https://scholar.google.com/citations?user=Z4LgebkAAAAJ&hl'>Junjun He</a> and Dr. <a href='https://scholar.google.com/citations?hl=zh-CN&user=UFBrJOAAAAAJ&view_op=list_works'>Jin Ye</a>. <img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations&cacheSeconds=300">

<p class="collab-note">🤝 I'm always happy to connect with fellow researchers and new friends. If you'd like to collaborate or just chat, feel free to <a href="mailto:{{ site.author.email }}">drop me an email</a> or set up a coffee chat ☕</p>

<span class='anchor' id='-educations'></span>

# 🎓 Educations

<div class="edu-entry"><img src="images/logo-rutgers.png" alt="Rutgers" class="edu-logo"><div><em>2026.09 - Present</em>, Ph.D. in Industrial and Systems Engineering, Rutgers University, New Brunswick, New Jersey, USA.</div></div>

<div class="edu-entry"><img src="images/logo-sit.png" alt="SIT" class="edu-logo"><div><em>2025.09 - 2026.08</em>, Ph.D. Candidate in Systems Engineering, Stevens Institute of Technology, New Jersey, USA.</div></div>

<div class="edu-entry"><img src="images/logo-ecnu.svg" alt="ECNU" class="edu-logo"><div><em>2022.09 - 2025.06</em>, M.Eng. in Computer Technology, East China Normal University, Shanghai, China.</div></div>

<div class="edu-entry"><img src="images/logo-tgu.png" alt="TGU" class="edu-logo"><div><em>2018.09 - 2022.06</em>, B.Eng. in Network Engineering (minor in Public Utilities Management), Tianjin Polytechnic University, Tianjin, China.</div></div>

<span class='anchor' id='-publications'></span>


# 📝 Selected Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2024</div><img src='images/pub-sammed3d-moe.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

-	`Wang G*`, Ye J\*, Cheng J, Li T, Chen Z, Cai J, He J, Zhuang B. SAM-Med3D-MoE: Towards a Non-Forgetting Segment Anything Model via Mixture of Experts for 3D Medical Image Segmentation[J]. arXiv preprint arXiv:2407.04938, 2024. Accepted by MICCAI2024.
[[PDF]](https://arxiv.org/pdf/2407.04938) <span class='show_paper_citations' data='avkysggAAAAJ:9yKSN-GCB0IC'></span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Brain Informatics 2026</div><img src='images/pub-neuroweaver.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

-	`Wang G`, Yang S, Liu F. NeuroWeaver: An Autonomous Evolutionary Agent for Exploring the Programmatic Space of EEG Analysis Pipelines[J]. arXiv preprint arXiv:2602.13473, 2026. Accepted by the 19th International Conference on Brain Informatics (BI 2026). [[PDF]](https://www.arxiv.org/pdf/2602.13473) <span class='show_paper_citations' data='avkysggAAAAJ:WF5omc3nYNoC'></span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/pub-neuronarrator.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

-	`Wang G*`, Yang S\*, Ding J-E, Zhu H, Liu F. NeuroNarrator: A Generalist EEG-to-Text Foundation Model for Clinical Interpretation via Spectro-Spatial Grounding and Temporal State-Space Reasoning[J]. arXiv preprint arXiv:2603.16880, 2026. [[PDF]](https://arxiv.org/pdf/2603.16880) <span class='show_paper_citations' data='avkysggAAAAJ:0EnyYjriUFMC'></span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/pub-seeeeg.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

-	`Wang G`, Liu F. Your Vision Foundation Model Is Secretly an EEG Foundation Model[J]. arXiv preprint arXiv:2611.17031, 2026. [[PDF]](https://arxiv.org/pdf/2611.17031) <span class='show_paper_citations' data='avkysggAAAAJ:kNdYIx-mwKoC'></span>

</div>
</div>

{% comment %}
Under review (INFORMS Journal on Data Science); hidden until the preprint is
public. Delete this comment/endcomment pair to show it again.

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Under Review</div><img src='images/pub-spice.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

-	`Wang G`, Liu F. The Subject Is the Prompt: Test-Time In-Context Calibration of Frozen EEG Decoders Without Learning. Submitted to INFORMS Journal on Data Science.

</div>
</div>
{% endcomment %}

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Nature Cancer 2026</div><img src='images/pub-slidechat-nc.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

-	Chen Y, Ma C, Li Q, Yan F, Chen Y, Li T, Ye J, Hu M, Lin Y, Li Y, `Wang G`, Xu H, Dong H, Wang X, Xu X, Zhou Y, Zhu X, Yang S, Wang X, Zhang L, Qiao Y, Yu R, He J, Ji Y. SlideChat is a multimodal generative artificial intelligence assistant for whole-slide computational pathology across cancer types. Nature Cancer, 2026.[[Paper]](https://www.nature.com/articles/s43018-026-01220-4)[[Homepage]](https://uni-medical.github.io/SlideChat.github.io/) <span class='show_paper_citations' data='avkysggAAAAJ:3fE2CSJIrl8C'></span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2024</div><img src='images/pub-gmai-mmbench.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

-	Chen P\*, Ye J\*, `Wang G*`, Li Y, Deng Z, Li W, Li T, Duan H, Huang Z, Su Y, Wang B, Zhang S, Fu B, Cai J, Zhuang B, Seibel EJ, He J, Qiao Y. GMAI-MMBench: A Comprehensive Multimodal Evaluation Benchmark Towards General Medical AI[J]. arXiv preprint arXiv:2408.03361, 2024. Accepted by NeurIPS2024.
[[PDF]](https://arxiv.org/pdf/2408.03361) [[Homepage]](https://uni-medical.github.io/GMAI-MMBench.github.io/) <span class='show_paper_citations' data='avkysggAAAAJ:2osOgNQ5qMEC'></span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2025</div><img src='images/pub-slidechat.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

-	Chen Y\*, `Wang G*`, Ji Y\*, Li Y, Ye J, Li T, Hu M, Yu R, Qiao Y, He J. SlideChat: A Large Vision-Language Assistant for Whole-Slide Pathology Image Understanding[J]. arXiv preprint arXiv:2410.11761, 2024. Accepted by CVPR2025.[[PDF]](https://arxiv.org/pdf/2410.11761)[[Homepage]](https://uni-medical.github.io/SlideChat.github.io/) <span class='show_paper_citations' data='avkysggAAAAJ:UeHWp8X0CEIC'></span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Biomedical Signal Processing and Control</div><img src='images/pub-afd-polyp.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

-	Zou S\*, `Wang G*`, Zhang Y\*, Shen Y, Yuan M, Su Y. Adaptive feature decoupled network for polyp segmentation. Accepted by Biomedical Signal Processing and Control.[[PDF]](https://www.sciencedirect.com/science/article/pii/S1746809425008389?dgcid=coauthor) <span class='show_paper_citations' data='avkysggAAAAJ:YsMSGLbcyi4C'></span>

</div>
</div>

<span class='anchor' id='-full-publications'></span>

# 📚 Full Publication List

<p class="gs-pub-note">This list is automatically synced from my <a href="https://scholar.google.com/citations?user=avkysggAAAAJ" target="_blank" rel="noopener">Google Scholar</a> profile<span id="gs-pub-updated"></span>.</p>

<div id="gs-pub-list"><p class="gs-pub-note">Loading publication list from Google Scholar…</p></div>

<span class='anchor' id='-academic-services'></span>

# 📖 Academic Services

**Journal Reviewer**
- Pattern Recognition
- IEEE Journal of Biomedical and Health Informatics (JBHI)
- Brain Informatics
- Frontiers in Radiology

**Conference Reviewer**
- The 40th IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR 2027)
- The 30th International Conference on Information Processing in Medical Imaging (IPMI 2027)
- The 29th International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI 2026)

<span class='anchor' id='-invited-talks'></span>

# 💬 Invited Talks

- *2026.03.27*, Rutgers University

<span class='anchor' id='-honors-and-awards'></span>

# 🏅 Honors and Awards
- Provost Doctoral Fellowship, Stevens Institute of Technology
- Chinese National scholarship
- Tianjin Municipal People's Government Scholarship
- President's first scholarship
- H Award in the American Collegiate Mathematical Contest in Modeling
<!-- - Blue Bridge Cup C/C++ Group National Competition third prize -->
- Second prize of Asia-Pacific University Students Mathematical Contest in Modeling

<span class='anchor' id='-internships'></span>

# 💻 Internships

- <span class="entry-date">*2025.02 - 2025.06*</span> INTSIG Information Co., Ltd.
- <span class="entry-date">*2024.09 - 2024.11*</span> Shanghai Artificial Intelligence Laboratory
- <span class="entry-date">*2024.07 - 2024.08*</span> Nomura Information Technology Shanghai Co., Ltd (NTSH)
- <span class="entry-date">*2023.12 - 2024.06*</span> Shanghai Artificial Intelligence Laboratory
- <span class="entry-date">*2023.09 - 2023.11*</span> Ubiquant Investment (Beijing) Corp.
- <span class="entry-date">*2023.02 - 2023.06*</span> <a href="https://www.ilambda.com/About-us">iLambda</a> Corp.
