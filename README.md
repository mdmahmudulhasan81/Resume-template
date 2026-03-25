# Resume-template

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CV Studio | Premium Resume Builder</title>
  <style>
    :root{
      --bg:#f5f7fb;
      --panel:#ffffff;
      --text:#111827;
      --muted:#6b7280;
      --line:#e5e7eb;
      --accent:#2563eb;
      --accent-dark:#1d4ed8;
      --shadow:0 10px 30px rgba(0,0,0,.08);
      --radius:18px;
      --max:1400px;
    }

    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{
      margin:0;
      font-family: Inter, Arial, Helvetica, sans-serif;
      background:var(--bg);
      color:var(--text);
      line-height:1.5;
    }

    a{text-decoration:none;color:inherit}
    button,input,textarea{font:inherit}

    .container{
      width:min(var(--max), calc(100% - 32px));
      margin:auto;
    }

    /* Header */
    .site-header{
      position:sticky;
      top:0;
      z-index:50;
      backdrop-filter: blur(12px);
      background:rgba(245,247,251,.82);
      border-bottom:1px solid rgba(229,231,235,.8);
    }
    .nav{
      display:flex;
      align-items:center;
      justify-content:space-between;
      min-height:72px;
      gap:16px;
    }
    .brand{
      font-size:1.2rem;
      font-weight:800;
      letter-spacing:.2px;
    }
    .nav-links{
      display:flex;
      gap:18px;
      align-items:center;
      color:var(--muted);
      font-weight:600;
    }
    .btn{
      border:none;
      border-radius:999px;
      padding:12px 18px;
      cursor:pointer;
      transition:.2s ease;
      font-weight:700;
    }
    .btn-primary{
      background:var(--accent);
      color:#fff;
      box-shadow: var(--shadow);
    }
    .btn-primary:hover{background:var(--accent-dark);transform:translateY(-1px)}
    .btn-secondary{
      background:#fff;
      color:var(--text);
      border:1px solid var(--line);
    }
    .btn-secondary:hover{transform:translateY(-1px)}

    /* Hero */
    .hero{
      padding:56px 0 24px;
    }
    .hero-grid{
      display:grid;
      grid-template-columns:1.15fr .85fr;
      gap:28px;
      align-items:center;
    }
    .eyebrow{
      display:inline-block;
      background:#eaf2ff;
      color:var(--accent);
      padding:8px 12px;
      border-radius:999px;
      font-size:.88rem;
      font-weight:700;
      margin-bottom:14px;
    }
    h1{
      font-size:clamp(2rem, 4vw, 4rem);
      line-height:1.08;
      margin:0 0 16px;
    }
    .hero p{
      margin:0 0 22px;
      color:var(--muted);
      font-size:1.05rem;
      max-width:62ch;
    }
    .hero-actions{
      display:flex;
      flex-wrap:wrap;
      gap:12px;
      margin-bottom:22px;
    }
    .trust{
      display:flex;
      flex-wrap:wrap;
      gap:16px;
      color:var(--muted);
      font-size:.95rem;
      font-weight:600;
    }
    .hero-card{
      background:linear-gradient(180deg, #ffffff 0%, #f8fbff 100%);
      border:1px solid var(--line);
      border-radius:28px;
      box-shadow:var(--shadow);
      padding:24px;
    }
    .mini-cv{
      background:#fff;
      border:1px solid var(--line);
      border-radius:20px;
      padding:22px;
      box-shadow:0 8px 24px rgba(0,0,0,.05);
    }
    .mini-name{font-size:1.45rem;font-weight:800}
    .mini-role{color:var(--accent);font-weight:700;margin-bottom:10px}
    .mini-line{height:10px;border-radius:999px;background:#eef2f7;margin:10px 0}
    .mini-line.w70{width:70%}
    .mini-line.w90{width:90%}
    .mini-line.w50{width:50%}

    /* Features */
    .features{
      padding:24px 0 12px;
    }
    .section-head{
      text-align:center;
      margin-bottom:22px;
    }
    .section-head h2{
      margin:0 0 8px;
      font-size:clamp(1.6rem, 2.5vw, 2.4rem);
    }
    .section-head p{
      margin:0;
      color:var(--muted);
    }
    .feature-grid{
      display:grid;
      grid-template-columns:repeat(4,1fr);
      gap:18px;
    }
    .feature{
      background:var(--panel);
      border:1px solid var(--line);
      border-radius:20px;
      padding:20px;
      box-shadow:var(--shadow);
    }
    .feature h3{
      margin:0 0 8px;
      font-size:1.05rem;
    }
    .feature p{
      margin:0;
      color:var(--muted);
      font-size:.96rem;
    }

    /* Builder */
    .builder{
      padding:38px 0 60px;
    }
    .builder-grid{
      display:grid;
      grid-template-columns: minmax(320px, 480px) 1fr;
      gap:22px;
      align-items:start;
    }
    .panel{
      background:var(--panel);
      border:1px solid var(--line);
      border-radius:24px;
      box-shadow:var(--shadow);
    }
    .form-panel{
      padding:22px;
      position:sticky;
      top:92px;
      max-height:calc(100vh - 112px);
      overflow:auto;
    }
    .panel-title{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
      margin-bottom:14px;
    }
    .panel-title h3{
      margin:0;
      font-size:1.2rem;
    }
    .toolbar{
      display:flex;
      flex-wrap:wrap;
      gap:10px;
      margin-bottom:16px;
    }
    .toolbar .btn{
      padding:10px 14px;
      border-radius:12px;
    }

    .form-section{
      border-top:1px solid var(--line);
      padding-top:18px;
      margin-top:18px;
    }
    .form-section h4{
      margin:0 0 14px;
      font-size:1rem;
    }
    .field{
      margin-bottom:14px;
    }
    .field label{
      display:block;
      font-size:.92rem;
      font-weight:700;
      margin-bottom:7px;
    }
    .field input,
    .field textarea{
      width:100%;
      border:1px solid var(--line);
      background:#fff;
      border-radius:14px;
      padding:12px 14px;
      outline:none;
      transition:border-color .2s ease, box-shadow .2s ease;
    }
    .field input:focus,
    .field textarea:focus{
      border-color:#93c5fd;
      box-shadow:0 0 0 4px rgba(37,99,235,.08);
    }
    .field textarea{
      resize:vertical;
      min-height:84px;
    }
    .hint{
      color:var(--muted);
      font-size:.82rem;
      margin-top:4px;
    }

    /* Preview */
    .preview-wrap{
      padding:0;
      overflow:hidden;
    }
    .preview-top{
      display:flex;
      justify-content:space-between;
      align-items:center;
      padding:18px 20px;
      border-bottom:1px solid var(--line);
      background:#fff;
    }
    .preview-top h3{
      margin:0;
      font-size:1.1rem;
    }

    .resume-sheet{
      width:210mm;
      min-height:297mm;
      max-width:100%;
      background:#fff;
      margin:20px auto;
      box-shadow:0 18px 42px rgba(0,0,0,.1);
      border-radius:10px;
      overflow:hidden;
      border:1px solid #dbe2ea;
    }
    .resume-inner{
      display:grid;
      grid-template-columns: 33% 67%;
      min-height:297mm;
    }

    .sidebar{
      background:#0f172a;
      color:#fff;
      padding:28px 24px;
    }
    .main{
      padding:30px 30px 34px;
      background:#fff;
      color:#111827;
    }

    .name{
      font-size:2rem;
      line-height:1.1;
      font-weight:800;
      margin:0;
    }
    .role{
      margin:8px 0 0;
      color:#bfdbfe;
      font-weight:700;
      font-size:1rem;
    }

    .resume-block{
      margin-top:24px;
    }
    .resume-block:first-child{margin-top:0}
    .resume-block h5{
      margin:0 0 10px;
      text-transform:uppercase;
      letter-spacing:.08em;
      font-size:.8rem;
      font-weight:800;
    }
    .sidebar .resume-block h5{
      color:#93c5fd;
    }
    .main .resume-block h5{
      color:var(--accent);
      border-bottom:2px solid #dbeafe;
      padding-bottom:6px;
    }

    .contact-list,
    .simple-list{
      margin:0;
      padding:0;
      list-style:none;
    }
    .contact-list li,
    .simple-list li{
      margin-bottom:8px;
      word-break:break-word;
      color:inherit;
      font-size:.95rem;
    }
    .summary{
      color:#334155;
      margin:0;
      font-size:.97rem;
    }
    .item{
      margin-bottom:16px;
    }
    .item:last-child{margin-bottom:0}
    .item-title{
      font-weight:800;
      margin:0 0 3px;
    }
    .item-sub{
      color:#475569;
      margin:0 0 5px;
      font-weight:600;
      font-size:.95rem;
    }
    .item-desc{
      margin:0;
      color:#334155;
      font-size:.95rem;
      white-space:pre-line;
    }
    .skill-tags{
      display:flex;
      flex-wrap:wrap;
      gap:8px;
    }
    .tag{
      background:#e2e8f0;
      color:#0f172a;
      padding:6px 10px;
      border-radius:999px;
      font-size:.86rem;
      font-weight:700;
    }

    /* CTA */
    .cta{
      padding:0 0 64px;
    }
    .cta-box{
      background:linear-gradient(135deg,#111827,#1d4ed8);
      color:#fff;
      border-radius:28px;
      padding:34px 28px;
      text-align:center;
      box-shadow:var(--shadow);
    }
    .cta-box h2{margin:0 0 10px}
    .cta-box p{margin:0 0 18px;color:#dbeafe}

    footer{
      padding:24px 0 48px;
      text-align:center;
      color:var(--muted);
      font-size:.95rem;
    }

    /* Print */
    @page{
      size:A4;
      margin:0;
    }

    @media print{
      body{
        background:#fff;
      }
      .site-header, .hero, .features, .builder .form-panel, .preview-top, .cta, footer{
        display:none !important;
      }
      .container, .builder, .builder-grid, .preview-wrap{
        width:100%;
        max-width:none;
        margin:0;
        padding:0;
        display:block;
      }
      .panel{
        border:none;
        box-shadow:none;
      }
      .resume-sheet{
        width:210mm;
        min-height:297mm;
        margin:0;
        box-shadow:none;
        border:none;
        border-radius:0;
      }
    }

    /* Responsive */
    @media (max-width: 1100px){
      .hero-grid,
      .builder-grid,
      .feature-grid{
        grid-template-columns:1fr 1fr;
      }
      .form-panel{
        position:relative;
        top:auto;
        max-height:none;
      }
    }

    @media (max-width: 760px){
      .nav-links{
        display:none;
      }
      .hero-grid,
      .builder-grid,
      .feature-grid,
      .resume-inner{
        grid-template-columns:1fr;
      }
      .hero{
        padding-top:34px;
      }
      .resume-sheet{
        border-radius:0;
      }
      .sidebar,.main{
        padding:22px 18px;
      }
      .name{
        font-size:1.7rem;
      }
    }
  </style>
</head>
<body>
  <header class="site-header">
    <div class="container nav">
      <div class="brand">CV Studio</div>
      <nav class="nav-links">
        <a href="#features">Features</a>
        <a href="#builder">Builder</a>
        <a href="#contact">Contact</a>
      </nav>
      <a class="btn btn-primary" href="#builder">Build Your CV</a>
    </div>
  </header>

  <section class="hero">
    <div class="container hero-grid">
      <div>
        <span class="eyebrow">Premium Resume Builder</span>
        <h1>Create a CV that looks professional, modern, and memorable.</h1>
        <p>
          Build your resume in minutes with live preview, reusable template design,
          local save support, and clean PDF-ready output that feels premium and recruiter-friendly.
        </p>
        <div class="hero-actions">
          <a class="btn btn-primary" href="#builder">Build Your CV</a>
          <a class="btn btn-secondary" href="#builder">See Template</a>
        </div>
        <div class="trust">
          <span>Live Preview</span>
          <span>Save in Browser</span>
          <span>Print / PDF Ready</span>
          <span>Reusable Template</span>
        </div>
      </div>

      <div class="hero-card">
        <div class="mini-cv">
          <div class="mini-name">Mahmudul</div>
          <div class="mini-role"> Developer</div>
          <div class="mini-line w90"></div>
          <div class="mini-line w70"></div>
          <div class="mini-line w50"></div>
          <div style="height:16px"></div>
          <div class="mini-line w90"></div>
          <div class="mini-line w70"></div>
          <div class="mini-line w90"></div>
          <div class="mini-line w50"></div>
        </div>
      </div>
    </div>
  </section>

  <section class="features" id="features">
    <div class="container">
      <div class="section-head">
        <h2>Everything needed for a strong professional CV</h2>
        <p>Focused on clarity, elegance, usability, and fast resume creation.</p>
      </div>
      <div class="feature-grid">
        <div class="feature">
          <h3>Live CV Preview</h3>
          <p>See your resume update instantly while typing, so the final design is always visible.</p>
        </div>
        <div class="feature">
          <h3>Save CV Data</h3>
          <p>Your information is stored in the browser using localStorage for quick return edits.</p>
        </div>
        <div class="feature">
          <h3>Reusable Template</h3>
          <p>Use the same polished structure again and again for your own portfolio and clients.</p>
        </div>
        <div class="feature">
          <h3>Print / PDF Ready</h3>
          <p>Designed for clean A4 printing so users can save their CV as PDF directly from browser.</p>
        </div>
      </div>
    </div>
  </section>

  <section class="builder" id="builder">
    <div class="container builder-grid">
      <div class="panel form-panel">
        <div class="panel-title">
          <h3>Build Your Resume</h3>
        </div>

        <div class="toolbar">
          <button class="btn btn-primary" id="saveBtn" type="button">Save CV</button>
          <button class="btn btn-secondary" id="printBtn" type="button">Print / PDF</button>
          <button class="btn btn-secondary" id="resetBtn" type="button">Reset</button>
        </div>

        <form id="cvForm">
          <div class="form-section">
            <h4>Personal Information</h4>

            <div class="field">
              <label for="fullName">Full Name</label>
              <input id="fullName" name="fullName" placeholder="Mahmudul Hasan" />
            </div>

            <div class="field">
              <label for="jobTitle">Professional Title</label>
              <input id="jobTitle" name="jobTitle" placeholder="Data Science Student" />
            </div>

            <div class="field">
              <label for="summary">Profile Summary</label>
              <textarea id="summary" name="summary" placeholder="Write a short and strong summary about your strengths, direction, and value."></textarea>
            </div>

            <div class="field">
              <label for="email">Email</label>
              <input id="email" name="email" placeholder="yourmail@example.com" />
            </div>

            <div class="field">
              <label for="phone">Phone</label>
              <input id="phone" name="phone" placeholder="+8801XXXXXXXXX" />
            </div>

            <div class="field">
              <label for="address">Address</label>
              <input id="address" name="address" placeholder="Dhaka, Bangladesh" />
            </div>

            <div class="field">
              <label for="linkedin">LinkedIn</label>
              <input id="linkedin" name="linkedin" placeholder="linkedin.com/in/yourname" />
            </div>

            <div class="field">
              <label for="website">Website / Portfolio</label>
              <input id="website" name="website" placeholder="yourportfolio.com" />
            </div>
          </div>

          <div class="form-section">
            <h4>Skills</h4>
            <div class="field">
              <label for="skills">Skills</label>
              <textarea id="skills" name="skills" placeholder="JavaScript, HTML, CSS, React, Communication, Problem Solving"></textarea>
              <div class="hint">Use commas to separate skills.</div>
            </div>
          </div>

          <div class="form-section">
            <h4>Education</h4>
            <div class="field">
              <label for="education">Education</label>
              <textarea id="education" name="education" placeholder="BSc in Computer Science | XYZ University | 2022–2026&#10;HSC | ABC College | 2020–2022"></textarea>
              <div class="hint">Write one education item per line.</div>
            </div>
          </div>

          <div class="form-section">
            <h4>Experience</h4>
            <div class="field">
              <label for="experience">Experience</label>
              <textarea id="experience" name="experience" placeholder="Frontend Intern | Tech Company | 2025&#10;Built responsive UI components and improved landing page performance by 20%.&#10;&#10;Freelance Web Designer | 2024&#10;Designed clean websites for small businesses."></textarea>
            </div>
          </div>

          <div class="form-section">
            <h4>Projects</h4>
            <div class="field">
              <label for="projects">Projects</label>
              <textarea id="projects" name="projects" placeholder="Portfolio Website&#10;Designed and developed a modern personal portfolio using HTML, CSS, and JavaScript.&#10;&#10;Student Result Dashboard&#10;Created a dashboard for visualizing academic performance with charts and filters."></textarea>
            </div>
          </div>

          <div class="form-section">
            <h4>Certifications</h4>
            <div class="field">
              <label for="certifications">Certifications</label>
              <textarea id="certifications" name="certifications" placeholder="Google Data Analytics Certificate&#10;Responsive Web Design Certification"></textarea>
            </div>
          </div>

          <div class="form-section">
            <h4>Languages</h4>
            <div class="field">
              <label for="languages">Languages</label>
              <textarea id="languages" name="languages" placeholder="Bangla, English"></textarea>
              <div class="hint">Use commas to separate languages.</div>
            </div>
          </div>

          <div class="form-section">
            <h4>References</h4>
            <div class="field">
              <label for="references">References (Optional)</label>
              <textarea id="references" name="references" placeholder="Available upon request"></textarea>
            </div>
          </div>
        </form>
      </div>

      <div class="panel preview-wrap">
        <div class="preview-top">
          <h3>Live CV Preview</h3>
          <button class="btn btn-primary" id="printBtn2" type="button">Print Resume</button>
        </div>

        <div class="resume-sheet" id="resumeSheet">
          <div class="resume-inner">
            <aside class="sidebar">
              <div class="resume-block">
                <h1 class="name" id="previewName">Your Name</h1>
                <p class="role" id="previewRole">Professional Title</p>
              </div>

              <div class="resume-block">
                <h5>Contact</h5>
                <ul class="contact-list">
                  <li id="previewEmail">yourmail@example.com</li>
                  <li id="previewPhone">+8801XXXXXXXXX</li>
                  <li id="previewAddress">Dhaka, Bangladesh</li>
                  <li id="previewLinkedin">linkedin.com/in/yourname</li>
                  <li id="previewWebsite">yourportfolio.com</li>
                </ul>
              </div>

              <div class="resume-block">
                <h5>Skills</h5>
                <div class="skill-tags" id="previewSkills">
                  <span class="tag">Skill</span>
                </div>
              </div>

              <div class="resume-block">
                <h5>Languages</h5>
                <ul class="simple-list" id="previewLanguages">
                  <li>English</li>
                </ul>
              </div>

              <div class="resume-block">
                <h5>Certifications</h5>
                <ul class="simple-list" id="previewCertifications">
                  <li>Certification Name</li>
                </ul>
              </div>
            </aside>

            <main class="main">
              <div class="resume-block">
                <h5>Profile</h5>
                <p class="summary" id="previewSummary">
                  Write a strong summary that explains your strengths, direction, and what value you bring.
                </p>
              </div>

              <div class="resume-block">
                <h5>Education</h5>
                <div id="previewEducation"></div>
              </div>

              <div class="resume-block">
                <h5>Experience</h5>
                <div id="previewExperience"></div>
              </div>

              <div class="resume-block">
                <h5>Projects</h5>
                <div id="previewProjects"></div>
              </div>

              <div class="resume-block">
                <h5>References</h5>
                <p class="summary" id="previewReferences">Available upon request</p>
              </div>
            </main>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="cta">
    <div class="container">
      <div class="cta-box">
        <h2>Create a better first impression with a better CV.</h2>
        <p>Simple to build, elegant to present, and ready to save or export anytime.</p>
        <a class="btn btn-primary" href="#builder">Start Building Now</a>
      </div>
    </div>
  </section>

  <footer id="contact">
    <div class="container">
      CV Studio — Premium resume builder template for portfolio and client use.
    </div>
  </footer>

  <script>
    const STORAGE_KEY = "cv_studio_data";

    const fields = [
      "fullName", "jobTitle", "summary", "email", "phone", "address",
      "linkedin", "website", "skills", "education", "experience",
      "projects", "certifications", "languages", "references"
    ];

    const form = document.getElementById("cvForm");

    function escapeHtml(text) {
      const div = document.createElement("div");
      div.textContent = text || "";
      return div.innerHTML;
    }

    function lineItemsToHtml(text) {
      const lines = (text || "")
        .split("\n")
        .map(line => line.trim())
        .filter(Boolean);

      if (!lines.length) return '<p class="summary">Not added yet.</p>';

      return lines.map(line => `
        <div class="item">
          <p class="item-title">${escapeHtml(line)}</p>
        </div>
      `).join("");
    }

    function paragraphBlocksToHtml(text) {
      const blocks = (text || "")
        .split(/\n\s*\n/)
        .map(block => block.trim())
        .filter(Boolean);

      if (!blocks.length) return '<p class="summary">Not added yet.</p>';

      return blocks.map(block => {
        const lines = block.split("\n").map(l => l.trim()).filter(Boolean);
        const title = lines[0] || "";
        const desc = lines.slice(1).join("\n") || "";
        return `
          <div class="item">
            <p class="item-title">${escapeHtml(title)}</p>
            ${desc ? `<p class="item-desc">${escapeHtml(desc)}</p>` : ""}
          </div>
        `;
      }).join("");
    }

    function commaTagsToHtml(text) {
      const items = (text || "")
        .split(",")
        .map(item => item.trim())
        .filter(Boolean);

      if (!items.length) return '<span class="tag">Add skills</span>';

      return items.map(item => `<span class="tag">${escapeHtml(item)}</span>`).join("");
    }

    function commaListToHtml(text) {
      const items = (text || "")
        .split(",")
        .map(item => item.trim())
        .filter(Boolean);

      if (!items.length) return "<li>Not added yet</li>";

      return items.map(item => `<li>${escapeHtml(item)}</li>`).join("");
    }

    function getData() {
      const data = {};
      fields.forEach(id => {
        data[id] = document.getElementById(id).value.trim();
      });
      return data;
    }

    function setData(data) {
      fields.forEach(id => {
        if (data[id] !== undefined) {
          document.getElementById(id).value = data[id];
        }
      });
    }

    function updatePreview() {
      const data = getData();

      document.getElementById("previewName").textContent = data.fullName || "Your Name";
      document.getElementById("previewRole").textContent = data.jobTitle || "Professional Title";
      document.getElementById("previewSummary").textContent =
        data.summary || "Write a strong summary that explains your strengths, direction, and what value you bring.";

      document.getElementById("previewEmail").textContent = data.email || "yourmail@example.com";
      document.getElementById("previewPhone").textContent = data.phone || "+8801XXXXXXXXX";
      document.getElementById("previewAddress").textContent = data.address || "Dhaka, Bangladesh";
      document.getElementById("previewLinkedin").textContent = data.linkedin || "linkedin.com/in/yourname";
      document.getElementById("previewWebsite").textContent = data.website || "yourportfolio.com";

      document.getElementById("previewSkills").innerHTML = commaTagsToHtml(data.skills);
      document.getElementById("previewLanguages").innerHTML = commaListToHtml(data.languages);
      document.getElementById("previewCertifications").innerHTML = lineItemsToHtml(data.certifications);

      document.getElementById("previewEducation").innerHTML = lineItemsToHtml(data.education);
      document.getElementById("previewExperience").innerHTML = paragraphBlocksToHtml(data.experience);
      document.getElementById("previewProjects").innerHTML = paragraphBlocksToHtml(data.projects);
      document.getElementById("previewReferences").textContent = data.references || "Available upon request";
    }

    function saveData() {
      const data = getData();
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
      alert("CV saved successfully in your browser.");
    }

    function loadData() {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (!raw) return;
      try {
        const data = JSON.parse(raw);
        setData(data);
      } catch (e) {
        console.error("Failed to load saved CV data.", e);
      }
    }

    function resetData() {
      const confirmed = confirm("Are you sure you want to clear all CV data?");
      if (!confirmed) return;
      localStorage.removeItem(STORAGE_KEY);
      form.reset();
      updatePreview();
    }

    fields.forEach(id => {
      document.getElementById(id).addEventListener("input", updatePreview);
    });

    document.getElementById("saveBtn").addEventListener("click", saveData);
    document.getElementById("printBtn").addEventListener("click", () => window.print());
    document.getElementById("printBtn2").addEventListener("click", () => window.print());
    document.getElementById("resetBtn").addEventListener("click", resetData);

    loadData();
    updatePreview();
  </script>
</body>
</html>
