<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Module 15 - Online Coaching Business | The Creator Plug Academy</title>
  <style>
    :root {
      --ink: #24192f;
      --muted: #6f6178;
      --panel: #ffffff;
      --gold: #d9a441;
      --gold-soft: #fff2c9;
      --rose: #f05d8a;
      --teal: #18a6a7;
      --violet: #4d2770;
      --violet-deep: #241332;
      --line: #eadfce;
      --shadow: 0 18px 40px rgba(48, 31, 61, 0.14);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at 14% 8%, rgba(240, 93, 138, 0.15), transparent 28%),
        radial-gradient(circle at 88% 4%, rgba(24, 166, 167, 0.16), transparent 26%),
        linear-gradient(180deg, #fffaf1 0%, #f8f1e7 45%, #f4ebdd 100%);
      line-height: 1.6;
    }
    a { color: #2c6f91; font-weight: 800; }
    .page { width: min(1120px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 56px; }
    .hero {
      background: linear-gradient(135deg, rgba(36, 19, 50, 0.96), rgba(77, 39, 112, 0.92));
      color: #fff;
      border-radius: 8px;
      padding: 34px;
      box-shadow: var(--shadow);
      position: relative;
      overflow: hidden;
    }
    .hero:after {
      content: "";
      position: absolute;
      right: -78px;
      top: -82px;
      width: 260px;
      height: 260px;
      border: 2px solid rgba(217, 164, 65, 0.36);
      transform: rotate(20deg);
    }
    .eyebrow {
      display: inline-flex;
      background: rgba(217, 164, 65, 0.18);
      border: 1px solid rgba(217, 164, 65, 0.45);
      color: #ffe3a0;
      border-radius: 8px;
      padding: 7px 11px;
      font-size: 13px;
      font-weight: 800;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }
    h1, h2, h3 { line-height: 1.15; margin: 0; }
    h1 { max-width: 850px; margin-top: 18px; font-size: clamp(34px, 6vw, 70px); }
    .subtitle { max-width: 840px; margin: 18px 0 0; color: #f6e9d6; font-size: 18px; }
    .quick-links { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 24px; position: relative; z-index: 1; }
    .quick-links a, .button-link, .copy-button {
      appearance: none;
      border: 0;
      border-radius: 8px;
      background: var(--gold);
      color: #241332;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-family: inherit;
      font-size: 14px;
      font-weight: 900;
      line-height: 1;
      min-height: 42px;
      padding: 12px 14px;
      text-decoration: none;
    }
    .quick-links a:hover, .button-link:hover, .copy-button:hover { background: #f1c761; }
    .button-link.secondary { background: #ffffff; border: 1px solid var(--line); color: var(--violet); }
    .hero-grid, .three-col { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 26px; }
    .hero-card {
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 8px;
      padding: 18px;
      min-height: 126px;
    }
    .hero-card strong { color: #ffe1a1; display: block; font-size: 15px; text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 8px; }
    .section {
      margin-top: 24px;
      background: rgba(255, 255, 255, 0.88);
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 28px;
      box-shadow: 0 10px 24px rgba(48, 31, 61, 0.08);
    }
    .section h2 { color: var(--violet-deep); font-size: clamp(25px, 3vw, 38px); margin-bottom: 12px; }
    .section-intro { max-width: 880px; color: var(--muted); margin: 0 0 20px; }
    .two-col { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .card { background: var(--panel); border: 1px solid var(--line); border-radius: 8px; padding: 20px; }
    .card h3 { color: var(--violet); font-size: 20px; margin-bottom: 8px; }
    .tag { display: inline-block; border-radius: 8px; padding: 5px 9px; margin-bottom: 12px; background: var(--gold-soft); color: #765210; font-weight: 800; font-size: 12px; text-transform: uppercase; letter-spacing: 0.06em; }
    ul, ol { margin: 10px 0 0 20px; padding: 0; }
    li { margin: 8px 0; }
    .link-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 24px; }
    .lesson-link { background: #fff; border: 1px solid var(--line); border-radius: 8px; color: var(--violet-deep); display: block; font-weight: 800; padding: 14px; text-decoration: none; }
    .lesson-link:hover { border-color: var(--gold); box-shadow: 0 8px 20px rgba(48, 31, 61, 0.1); transform: translateY(-1px); }
    .lesson { display: grid; grid-template-columns: 84px 1fr; gap: 16px; border-top: 1px solid var(--line); padding: 20px 0; }
    .lesson:first-of-type { border-top: 0; padding-top: 0; }
    .lesson-number {
      width: 64px;
      height: 64px;
      border-radius: 8px;
      background: linear-gradient(135deg, var(--violet), var(--rose));
      color: #fff;
      display: grid;
      place-items: center;
      font-size: 24px;
      font-weight: 900;
      box-shadow: 0 12px 22px rgba(77, 39, 112, 0.22);
    }
    .lesson-number a { color: #fff; display: grid; height: 100%; place-items: center; text-decoration: none; width: 100%; }
    .callout { border-left: 5px solid var(--gold); background: #fff7dc; padding: 16px 18px; border-radius: 8px; margin-top: 16px; }
    .warning { border-left-color: var(--rose); background: #fff0f5; }
    table { width: 100%; border-collapse: collapse; overflow: hidden; border-radius: 8px; background: #fff; border: 1px solid var(--line); }
    th, td { text-align: left; vertical-align: top; border-bottom: 1px solid var(--line); padding: 14px; }
    th { background: var(--violet-deep); color: #fff; font-size: 13px; text-transform: uppercase; letter-spacing: 0.06em; }
    tr:last-child td { border-bottom: 0; }
    .script-box { background: #241332; color: #fdf5e8; border-radius: 8px; padding: 18px; font-family: "Courier New", Courier, monospace; font-size: 14px; line-height: 1.55; white-space: pre-wrap; }
    .copy-row { align-items: center; display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; margin-bottom: 10px; }
    .checklist { list-style: none; margin-left: 0; }
    .checklist li { padding-left: 34px; position: relative; }
    .checklist li:before { content: ""; position: absolute; left: 0; top: 5px; width: 19px; height: 19px; border-radius: 5px; border: 2px solid var(--teal); background: #efffff; }
    .footer { margin-top: 24px; text-align: center; color: var(--muted); font-size: 14px; }
    @media (max-width: 820px) {
      .hero { padding: 24px; }
      .hero-grid, .two-col, .three-col, .link-grid { grid-template-columns: 1fr; }
      .lesson { grid-template-columns: 1fr; }
      table, thead, tbody, th, td, tr { display: block; }
      th { display: none; }
      td { border-bottom: 0; padding: 12px 14px; }
      tr { border-bottom: 1px solid var(--line); padding: 8px 0; }
    }
  </style>
</head>
<body>
  <main class="page" id="top">
    <section class="hero">
      <span class="eyebrow">The Creator Plug Academy - Module 15</span>
      <h1>Online Coaching Business</h1>
      <p class="subtitle">
        A complete system for turning knowledge, experience, and transformation into an ethical online coaching offer with clear positioning, sales scripts, delivery structure, client boundaries, and repeatable growth.
      </p>
      <nav class="quick-links" aria-label="Module quick links">
        <a href="#overview">Overview</a>
        <a href="#lessons">Lessons</a>
        <a href="#offer-builder">Offer Builder</a>
        <a href="#scripts">Scripts</a>
        <a href="#delivery">Delivery</a>
        <a href="#content">Content</a>
        <a href="#challenge">Challenge</a>
        <a href="#worksheets">Worksheets</a>
        <a href="#sources">Sources</a>
      </nav>
      <div class="hero-grid">
        <div class="hero-card"><strong>Best For</strong>Creators who want to package their knowledge into coaching, mentoring, accountability, or guided implementation.</div>
        <div class="hero-card"><strong>Core Skill</strong>Turning a client problem into a clear promise, structured process, ethical sales conversation, and repeatable client experience.</div>
        <div class="hero-card"><strong>Final Outcome</strong>A ready-to-sell coaching offer with positioning, pricing logic, onboarding, session flow, content plan, and client boundaries.</div>
      </div>
    </section>

    <section class="section" id="overview">
      <h2>Module Overview</h2>
      <p class="section-intro">
        Online coaching is one of the fastest ways for a creator to monetize knowledge because it does not require a giant audience, a huge product catalog, or complicated tech. But coaching only works long-term when the offer is specific, the promise is honest, the delivery is organized, and the coach knows the difference between helping, overpromising, and doing the client's work for them.
      </p>
      <div class="two-col">
        <div class="card">
          <span class="tag">What students learn</span>
          <ul>
            <li>How to choose a coaching niche based on lived experience, skill, proof, and demand.</li>
            <li>How to create a clear coaching offer with a specific client, problem, outcome, and time frame.</li>
            <li>How to price and package one-on-one, group, and VIP day coaching.</li>
            <li>How to run ethical sales calls without pressure or fake income claims.</li>
            <li>How to onboard clients, run sessions, track progress, and set boundaries.</li>
          </ul>
        </div>
        <div class="card">
          <span class="tag">Important distinction</span>
          <ul>
            <li><strong>Coaching</strong> helps clients think, decide, plan, practice, and stay accountable.</li>
            <li><strong>Consulting</strong> gives direct expert recommendations and strategy.</li>
            <li><strong>Done-for-you services</strong> complete the work for the client.</li>
            <li><strong>Licensed advice</strong> like therapy, legal, medical, or financial advice should not be blurred into creator coaching.</li>
          </ul>
        </div>
      </div>
      <div class="callout warning">
        <strong>Ethics note:</strong> Coaching can be powerful, but do not promise guaranteed income, guaranteed followers, guaranteed healing, or guaranteed business results. Teach students to be clear about what they provide: support, strategy, education, accountability, and guidance.
      </div>
    </section>

    <section class="section" id="lessons">
      <h2>Full Lesson Plan</h2>
      <p class="section-intro">This is the in-depth curriculum for the Online Coaching Business module.</p>
      <div class="link-grid">
        <a class="lesson-link" href="#lesson-1">1. What Online Coaching Is</a>
        <a class="lesson-link" href="#lesson-2">2. Choose a Profitable Coaching Niche</a>
        <a class="lesson-link" href="#lesson-3">3. Define the Dream Client</a>
        <a class="lesson-link" href="#lesson-4">4. Build the Coaching Promise</a>
        <a class="lesson-link" href="#lesson-5">5. Package and Price the Offer</a>
        <a class="lesson-link" href="#lesson-6">6. Build the Coaching Framework</a>
        <a class="lesson-link" href="#lesson-7">7. Create the Sales Path</a>
        <a class="lesson-link" href="#lesson-8">8. Run Sales Calls</a>
        <a class="lesson-link" href="#lesson-9">9. Onboard and Deliver</a>
        <a class="lesson-link" href="#lesson-10">10. Retain, Renew, and Improve</a>
      </div>

      <div class="lesson" id="lesson-1">
        <div class="lesson-number"><a href="#lessons">1</a></div>
        <div>
          <h3>What Online Coaching Is</h3>
          <p>Online coaching is a paid support relationship where a coach helps a client move from a current problem to a desired outcome through calls, questions, strategy, accountability, feedback, resources, and action steps.</p>
          <div class="three-col">
            <div class="card"><h3>Coaching Helps With</h3><ul><li>clarity</li><li>decision-making</li><li>implementation</li><li>confidence</li><li>accountability</li><li>skill practice</li></ul></div>
            <div class="card"><h3>Coaching Does Not Mean</h3><ul><li>guaranteeing results</li><li>being available all day</li><li>doing all the work</li><li>acting outside your qualifications</li></ul></div>
            <div class="card"><h3>Best Beginner Format</h3><p>Start with one clear 4-week or 6-week offer. Keep the promise specific, the delivery simple, and the client action steps measurable.</p></div>
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-2">
        <div class="lesson-number"><a href="#lessons">2</a></div>
        <div>
          <h3>Choose a Profitable Coaching Niche</h3>
          <p>A good coaching niche sits at the intersection of what the coach can help with, what people actively want, and what the client believes is worth paying for.</p>
          <table>
            <thead><tr><th>Niche Signal</th><th>Questions to Ask</th><th>Examples</th></tr></thead>
            <tbody>
              <tr><td>Skill Proof</td><td>What have I done, built, improved, survived, learned, or helped others do?</td><td>TikTok growth, digital products, content confidence, creator store setup, UGC pitching.</td></tr>
              <tr><td>Market Pain</td><td>What problem do people complain about repeatedly?</td><td>No sales, no content ideas, fear of posting, messy offers, inconsistent posting.</td></tr>
              <tr><td>Buyer Motivation</td><td>Why would someone pay to solve this faster?</td><td>Income, clarity, confidence, time savings, accountability, or step-by-step support.</td></tr>
              <tr><td>Transformation</td><td>What before-and-after can I guide?</td><td>Confused beginner to launched store. Silent creator to 30 posted videos. Idea to first paid offer.</td></tr>
            </tbody>
          </table>
          <div class="callout"><strong>Student action:</strong> List 10 problems your audience has. Circle the 3 you have the most proof, confidence, and interest in helping solve.</div>
        </div>
      </div>

      <div class="lesson" id="lesson-3">
        <div class="lesson-number"><a href="#lessons">3</a></div>
        <div>
          <h3>Define the Dream Client</h3>
          <p>The dream client is not just a demographic. It is a person with a current struggle, desire, obstacle, urgency, and readiness level.</p>
          <div class="script-box">Dream client profile:
They are currently struggling with ___.
They have tried ___, but it has not worked because ___.
They want ___ within ___.
They are willing to ___.
They are not a fit if ___.</div>
          <div class="two-col">
            <div class="card"><h3>Good Fit Client</h3><ul><li>has a clear problem</li><li>wants support now</li><li>will do the work</li><li>can respect boundaries</li><li>understands coaching is guidance</li></ul></div>
            <div class="card"><h3>Poor Fit Client</h3><ul><li>wants guaranteed results</li><li>expects the coach to do everything</li><li>does not want accountability</li><li>needs licensed support outside your scope</li></ul></div>
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-4">
        <div class="lesson-number"><a href="#lessons">4</a></div>
        <div>
          <h3>Build the Coaching Promise</h3>
          <p>The promise should be specific enough to be compelling and honest enough to be safe. Avoid promises like "make $10K in 30 days." A stronger promise focuses on process, skill, setup, clarity, or support.</p>
          <table>
            <thead><tr><th>Weak Promise</th><th>Better Promise</th><th>Why Better</th></tr></thead>
            <tbody>
              <tr><td>"I will help you make money online."</td><td>"I will help you choose one digital offer, build a simple sales page, and create a 14-day launch plan."</td><td>Specific, process-based, measurable.</td></tr>
              <tr><td>"I will make you confident."</td><td>"I will help you record 10 practice videos and publish your first 5 educational posts."</td><td>Turns confidence into action.</td></tr>
              <tr><td>"I will grow your TikTok."</td><td>"I will help you build 3 content pillars, write 30 hooks, and review your first 15 posts."</td><td>Shows what the client receives and controls.</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="lesson" id="lesson-5">
        <div class="lesson-number"><a href="#lessons">5</a></div>
        <div>
          <h3>Package and Price the Offer</h3>
          <p>Pricing depends on specificity, support level, coach experience, client value, time involved, and market positioning. Beginners should keep the first offer simple enough to deliver well.</p>
          <table>
            <thead><tr><th>Offer Type</th><th>Best For</th><th>Example Structure</th></tr></thead>
            <tbody>
              <tr><td>One-Time Strategy Session</td><td>Clients who need clarity, audit, or a plan.</td><td>90-minute call, intake form, action plan, replay, 7-day follow-up.</td></tr>
              <tr><td>4-Week Coaching Sprint</td><td>Beginners who need a focused transformation.</td><td>Weekly calls, homework, messaging support, templates, progress tracker.</td></tr>
              <tr><td>8-12 Week Program</td><td>Deeper implementation and accountability.</td><td>Weekly calls, curriculum, community, audits, milestone reviews.</td></tr>
              <tr><td>Group Coaching</td><td>Scaling beyond one-on-one time.</td><td>Weekly group calls, office hours, workbook, community feedback.</td></tr>
              <tr><td>VIP Day</td><td>Fast setup or intensive planning.</td><td>Half-day or full-day intensive plus prep form and post-day support.</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="lesson" id="lesson-6">
        <div class="lesson-number"><a href="#lessons">6</a></div>
        <div>
          <h3>Build the Coaching Framework</h3>
          <p>A framework makes coaching easier to explain, sell, and deliver. It gives clients confidence because they can see the path.</p>
          <div class="three-col">
            <div class="card"><span class="tag">Phase 1</span><h3>Diagnose</h3><p>Clarify the client's situation, obstacles, goals, and missing pieces.</p></div>
            <div class="card"><span class="tag">Phase 2</span><h3>Design</h3><p>Create the strategy, routine, offer, content plan, or action path.</p></div>
            <div class="card"><span class="tag">Phase 3</span><h3>Do</h3><p>Help the client implement, practice, publish, launch, sell, or test.</p></div>
            <div class="card"><span class="tag">Phase 4</span><h3>Review</h3><p>Look at feedback, data, emotions, and execution gaps.</p></div>
            <div class="card"><span class="tag">Phase 5</span><h3>Refine</h3><p>Improve what did not work and repeat what showed promise.</p></div>
            <div class="card"><span class="tag">Phase 6</span><h3>Repeat</h3><p>Build the client's independence so they can keep going after coaching ends.</p></div>
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-7">
        <div class="lesson-number"><a href="#lessons">7</a></div>
        <div>
          <h3>Create the Sales Path</h3>
          <p>The simplest coaching sales path is: content creates trust, CTA invites interest, application qualifies the client, sales call confirms fit, payment starts onboarding.</p>
          <table>
            <thead><tr><th>Step</th><th>Purpose</th><th>Tool</th></tr></thead>
            <tbody>
              <tr><td>Content</td><td>Show the problem, teach a small win, build trust.</td><td>TikTok, Instagram, YouTube, email, Facebook, Pinterest.</td></tr>
              <tr><td>CTA</td><td>Invite the right people to take the next step.</td><td>"Comment COACH," link in bio, application link, DM keyword.</td></tr>
              <tr><td>Application</td><td>Qualify readiness, fit, goals, and problem.</td><td>Google Form, Tally, Typeform, Jotform.</td></tr>
              <tr><td>Sales Call</td><td>Understand the client and offer the right next step.</td><td>Zoom, Google Meet, Calendly, Stan Store booking.</td></tr>
              <tr><td>Checkout</td><td>Collect payment and agreement.</td><td>Stan Store, Stripe, PayPal, HoneyBook, Dubsado, ThriveCart.</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="lesson" id="lesson-8">
        <div class="lesson-number"><a href="#lessons">8</a></div>
        <div>
          <h3>Run Ethical Sales Calls</h3>
          <p>A good sales call is a fit conversation, not pressure. The coach should understand the client's goal, problem, urgency, past attempts, readiness, budget, and expectations.</p>
          <div class="script-box">Sales call flow:
1. Set the frame.
2. Ask what made them book the call.
3. Clarify the desired outcome.
4. Ask what they have already tried.
5. Identify the gap.
6. Confirm readiness.
7. Explain the offer if it fits.
8. Explain what is included and not included.
9. Invite a clear decision without pressure.</div>
          <div class="callout warning"><strong>Never do this:</strong> Do not shame, bully, pressure, fake scarcity, promise unrealistic earnings, or tell someone they are not serious if they do not buy.</div>
        </div>
      </div>

      <div class="lesson" id="lesson-9">
        <div class="lesson-number"><a href="#lessons">9</a></div>
        <div>
          <h3>Onboard and Deliver the Coaching Experience</h3>
          <p>Strong onboarding reduces confusion and increases client trust. Clients should know exactly what happens after they pay.</p>
          <div class="two-col">
            <div class="card"><h3>Onboarding Checklist</h3><ul class="checklist"><li>Welcome email sent.</li><li>Client agreement signed.</li><li>Payment confirmed.</li><li>Intake form completed.</li><li>First call booked.</li><li>Communication rules explained.</li><li>Client tracker created.</li><li>First homework assigned.</li></ul></div>
            <div class="card"><h3>Session Flow</h3><ul><li>Check in on wins and obstacles.</li><li>Review last action steps.</li><li>Choose the session focus.</li><li>Coach, ask, teach, audit, or strategize.</li><li>Confirm next action steps.</li><li>Document decisions and deadlines.</li></ul></div>
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-10">
        <div class="lesson-number"><a href="#lessons">10</a></div>
        <div>
          <h3>Retain, Renew, and Improve</h3>
          <p>A coaching business grows when clients feel supported and the coach keeps improving the experience. Collect feedback, track progress, refine the offer, and ask for testimonials ethically.</p>
          <table>
            <thead><tr><th>Moment</th><th>What to Ask</th><th>What to Improve</th></tr></thead>
            <tbody>
              <tr><td>After first call</td><td>Was the next step clear?</td><td>Onboarding, recap, homework clarity.</td></tr>
              <tr><td>Mid-program</td><td>What feels useful and what feels confusing?</td><td>Support level, call structure, resource gaps.</td></tr>
              <tr><td>Final week</td><td>What changed from where you started?</td><td>Testimonials, case studies, renewal path.</td></tr>
              <tr><td>30 days later</td><td>What progress continued after coaching?</td><td>Long-term outcomes and follow-up offer.</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <section class="section" id="offer-builder">
      <h2>Coaching Offer Builder</h2>
      <p class="section-intro">Students can use this section to build their first coaching offer from scratch.</p>
      <div class="two-col">
        <div class="card">
          <div class="copy-row"><h3>Offer Clarity Worksheet</h3><button class="copy-button" type="button" data-copy-target="offer-worksheet">Copy Worksheet</button></div>
          <div class="script-box" id="offer-worksheet">My coaching offer helps:
___

They are struggling with:
___

They want:
___

The main outcome we will work toward is:
___

The time frame is:
___

The coaching format is:
___

What is included:
___

What is not included:
___

The price is:
___

The next step to apply or book is:
___</div>
        </div>
        <div class="card">
          <h3>Offer Naming Formula</h3>
          <ul>
            <li><strong>Outcome name:</strong> First Client Sprint, Confident Creator Coaching, Launch Your Store Intensive.</li>
            <li><strong>Audience name:</strong> Coaching for New Digital Product Sellers, Coaching for Faceless Creators.</li>
            <li><strong>Method name:</strong> The 4-Week Creator Clarity Sprint, The Content-to-Client Method.</li>
            <li><strong>Avoid:</strong> vague names like "Mindset Coaching" unless the transformation is clear.</li>
          </ul>
          <div class="callout"><strong>Strong name test:</strong> A stranger should understand who it is for and what it helps with in under 10 seconds.</div>
        </div>
      </div>
    </section>

    <section class="section" id="scripts">
      <h2>Copy-Ready Coaching Scripts</h2>
      <p class="section-intro">These scripts help students talk about coaching clearly without freezing, overexplaining, or sounding pushy.</p>
      <div class="two-col">
        <div class="card"><div class="copy-row"><h3>Simple CTA</h3><button class="copy-button" type="button" data-copy-target="simple-cta">Copy Script</button></div><div class="script-box" id="simple-cta">If you want help with ___, I have a coaching option where we work through ___ together. Send me the word ___ and I will send you the details.</div></div>
        <div class="card"><div class="copy-row"><h3>DM Reply</h3><button class="copy-button" type="button" data-copy-target="dm-reply">Copy Script</button></div><div class="script-box" id="dm-reply">Thank you for reaching out. Before I send details, can I ask what you are currently struggling with and what you would like help creating or improving?</div></div>
        <div class="card"><div class="copy-row"><h3>Application Invite</h3><button class="copy-button" type="button" data-copy-target="application-invite">Copy Script</button></div><div class="script-box" id="application-invite">Based on what you shared, my coaching may be a fit. The next step is to fill out this short application so I can understand your goals and make sure I can support you properly.</div></div>
        <div class="card"><div class="copy-row"><h3>Not a Fit Response</h3><button class="copy-button" type="button" data-copy-target="not-fit">Copy Script</button></div><div class="script-box" id="not-fit">Thank you for sharing that with me. I do not think my coaching is the best fit for what you need right now. I would rather be honest than sell you something that may not support you properly.</div></div>
        <div class="card"><div class="copy-row"><h3>Price Response</h3><button class="copy-button" type="button" data-copy-target="price-response">Copy Script</button></div><div class="script-box" id="price-response">The investment is $___ for ___. That includes ___. The goal is to help you ___. If you would like to move forward, I can send the checkout and onboarding steps.</div></div>
        <div class="card"><div class="copy-row"><h3>Boundary Reminder</h3><button class="copy-button" type="button" data-copy-target="boundary-reminder">Copy Script</button></div><div class="script-box" id="boundary-reminder">Quick reminder: coaching messages are reviewed during ___ hours. If you send something outside those times, I will respond during the next support window. This helps me give you focused support and keep the process organized.</div></div>
      </div>
    </section>

    <section class="section" id="delivery">
      <h2>Coaching Delivery System</h2>
      <p class="section-intro">A strong coaching business is not just sold well. It is delivered well. This section gives students a complete client experience map.</p>
      <table>
        <thead><tr><th>Stage</th><th>Client Experience</th><th>Coach Responsibility</th><th>Asset Needed</th></tr></thead>
        <tbody>
          <tr><td>Inquiry</td><td>Client understands what the offer helps with.</td><td>Answer questions and screen for fit.</td><td>Offer page, FAQ, DM script.</td></tr>
          <tr><td>Application</td><td>Client explains goals, problems, and readiness.</td><td>Review fit before inviting payment or call.</td><td>Application form.</td></tr>
          <tr><td>Payment</td><td>Client knows price, terms, and what happens next.</td><td>Provide checkout, agreement, and welcome steps.</td><td>Checkout page, agreement, invoice.</td></tr>
          <tr><td>Onboarding</td><td>Client feels guided and clear.</td><td>Send welcome email, booking link, intake form, communication rules.</td><td>Welcome email, intake form, client folder.</td></tr>
          <tr><td>Delivery</td><td>Client receives calls, feedback, homework, and support.</td><td>Run sessions, document decisions, maintain boundaries.</td><td>Session agenda, tracker, recap template.</td></tr>
          <tr><td>Completion</td><td>Client sees progress and knows next steps.</td><td>Review outcomes, collect feedback, offer next support if useful.</td><td>Exit survey, testimonial request, renewal option.</td></tr>
        </tbody>
      </table>
    </section>

    <section class="section" id="client-system">
      <h2>Client Boundaries and Scope</h2>
      <p class="section-intro">Boundaries protect the coach and the client. They make the coaching relationship feel professional instead of chaotic.</p>
      <div class="three-col">
        <div class="card"><h3>Time Boundaries</h3><ul><li>support hours</li><li>response window</li><li>call length</li><li>rescheduling rules</li><li>program end date</li></ul></div>
        <div class="card"><h3>Communication Boundaries</h3><ul><li>where messages happen</li><li>what can be sent for feedback</li><li>how many revisions are included</li><li>emergency boundaries</li><li>tone and respect expectations</li></ul></div>
        <div class="card"><h3>Scope Boundaries</h3><ul><li>what the coach teaches</li><li>what the coach does not advise on</li><li>client responsibility</li><li>no guaranteed results</li><li>referral to licensed professionals when needed</li></ul></div>
      </div>
      <div class="callout"><strong>Boundary sentence:</strong> "Here is what I can support you with inside this coaching container, and here is what falls outside the scope."</div>
    </section>

    <section class="section" id="content">
      <h2>Content Plan to Sell Coaching</h2>
      <p class="section-intro">Coaching clients usually need trust before they buy. Students should create content that shows they understand the problem, can teach small wins, have a clear process, and can support people responsibly.</p>
      <div class="three-col">
        <div class="card"><h3>Problem-Aware Content</h3><ul><li>"Signs your offer is too vague."</li><li>"Why your content is not bringing buyers."</li><li>"The reason you keep changing your niche."</li><li>"What to do when you have ideas but no plan."</li></ul></div>
        <div class="card"><h3>Process Content</h3><ul><li>"My 3-step client clarity process."</li><li>"How I audit a creator store."</li><li>"The weekly routine I give beginners."</li><li>"How I plan a 14-day launch."</li></ul></div>
        <div class="card"><h3>Proof Content</h3><ul><li>before-and-after client clarity</li><li>screenshots with permission</li><li>lessons from client calls</li><li>case studies without inflated claims</li></ul></div>
        <div class="card"><h3>Belief-Shift Content</h3><ul><li>"You do not need a huge audience to sell coaching."</li><li>"Your first offer does not need to be perfect."</li><li>"Selling is clearer when the problem is clearer."</li></ul></div>
        <div class="card"><h3>Invitation Content</h3><ul><li>"I have 3 spots for my 4-week sprint."</li><li>"Comment COACH if you want the details."</li><li>"Apply if you want support building your first offer."</li></ul></div>
        <div class="card"><h3>Authority Content</h3><ul><li>mistakes you see often</li><li>framework explanations</li><li>audit breakdowns</li><li>what you would change and why</li></ul></div>
      </div>
    </section>

    <section class="section" id="challenge">
      <h2>14-Day Coaching Business Launch Challenge</h2>
      <p class="section-intro">This challenge turns the module into action. Students finish with a clear offer, application, content plan, and first sales path.</p>
      <table>
        <thead><tr><th>Day</th><th>Assignment</th><th>Deliverable</th></tr></thead>
        <tbody>
          <tr><td>1</td><td>Choose one coaching niche and problem.</td><td>Niche statement.</td></tr>
          <tr><td>2</td><td>Define dream client and poor-fit client.</td><td>Client profile.</td></tr>
          <tr><td>3</td><td>Write the coaching promise.</td><td>Promise statement.</td></tr>
          <tr><td>4</td><td>Choose offer format and time frame.</td><td>Offer structure.</td></tr>
          <tr><td>5</td><td>Create the coaching framework.</td><td>3-6 phase method.</td></tr>
          <tr><td>6</td><td>Write application questions.</td><td>Application form draft.</td></tr>
          <tr><td>7</td><td>Write sales call flow.</td><td>Call script.</td></tr>
          <tr><td>8</td><td>Write onboarding email and boundaries.</td><td>Welcome email draft.</td></tr>
          <tr><td>9</td><td>Create session agenda template.</td><td>Session template.</td></tr>
          <tr><td>10</td><td>Write 10 coaching content ideas.</td><td>Content bank.</td></tr>
          <tr><td>11</td><td>Post one problem-aware piece of content.</td><td>Published post.</td></tr>
          <tr><td>12</td><td>Post one process or proof piece of content.</td><td>Published post.</td></tr>
          <tr><td>13</td><td>Make one coaching invitation.</td><td>CTA post or story.</td></tr>
          <tr><td>14</td><td>Review interest, questions, and next steps.</td><td>Launch review notes.</td></tr>
        </tbody>
      </table>
    </section>

    <section class="section" id="worksheets">
      <h2>Worksheets and Templates</h2>
      <div class="two-col">
        <div class="card">
          <div class="copy-row"><h3>Application Questions</h3><button class="copy-button" type="button" data-copy-target="application-questions">Copy Questions</button></div>
          <div class="script-box" id="application-questions">1. What made you interested in coaching right now?
2. What are you currently struggling with?
3. What have you already tried?
4. What would you like to accomplish in the next 30 to 90 days?
5. What support do you think you need most?
6. How much time can you commit each week?
7. Are you comfortable receiving feedback and completing action steps?
8. What questions do you have before moving forward?</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>Welcome Email</h3><button class="copy-button" type="button" data-copy-target="welcome-email">Copy Email</button></div>
          <div class="script-box" id="welcome-email">Subject: Welcome to ___

Hi ___,

I am excited to support you inside ___.

Here is what happens next:
1. Complete your intake form here: ___
2. Book your first session here: ___
3. Review the communication and support boundaries here: ___

Before our first call, please come prepared with:
___

I am looking forward to helping you work toward ___.

Talk soon,
___</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>Session Agenda</h3><button class="copy-button" type="button" data-copy-target="session-agenda">Copy Agenda</button></div>
          <div class="script-box" id="session-agenda">Session date:
Client:
Current win:
Current obstacle:
Last action step review:
Main focus for today's session:
Key discussion points:
Decisions made:
Next action steps:
Deadline:
Support needed before next call:</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>Testimonial Request</h3><button class="copy-button" type="button" data-copy-target="testimonial-request">Copy Request</button></div>
          <div class="script-box" id="testimonial-request">Hi ___,

It has been great supporting you through ___.

If you feel comfortable, I would love to hear your feedback:
1. Where were you before coaching?
2. What changed during the process?
3. What felt most helpful?
4. What would you tell someone considering this support?

Only share what feels honest and comfortable. Thank you for trusting me with this process.</div>
        </div>
      </div>
    </section>

    <section class="section" id="mistakes">
      <h2>Beginner Mistakes to Avoid</h2>
      <div class="two-col">
        <div class="card"><h3>Offering Too Many Things</h3><p>New coaches often offer mindset, branding, content, sales, business setup, and life coaching all at once. A specific offer is easier to trust and sell.</p></div>
        <div class="card"><h3>Promising Income Results</h3><p>Do not promise clients will make a specific amount. Focus on the process, skills, assets, support, and actions included.</p></div>
        <div class="card"><h3>No Boundaries</h3><p>If the coach is available 24/7, the business will become exhausting. Boundaries need to be explained before payment.</p></div>
        <div class="card"><h3>No Application</h3><p>Taking everyone creates problems. Applications help screen for fit, readiness, and scope.</p></div>
        <div class="card"><h3>Undercharging From Fear</h3><p>Low price does not fix unclear value. Improve the promise, delivery, and confidence instead of automatically discounting.</p></div>
        <div class="card"><h3>Confusing Coaching With Therapy</h3><p>Coaches should know when to refer out. Trauma, medical, legal, mental health, and financial advice may require licensed support.</p></div>
      </div>
    </section>

    <section class="section" id="completion">
      <h2>Module Completion Requirements</h2>
      <ul class="checklist">
        <li>Choose one coaching niche.</li>
        <li>Define your dream client and poor-fit client.</li>
        <li>Write your coaching promise.</li>
        <li>Choose one offer format and price.</li>
        <li>Create a 3-6 phase coaching framework.</li>
        <li>Write your application questions.</li>
        <li>Write your sales call flow.</li>
        <li>Create your onboarding email.</li>
        <li>Write 10 pieces of coaching content.</li>
        <li>Publish one coaching invitation.</li>
      </ul>
      <div class="callout"><strong>Completion statement:</strong> "I can explain who I coach, what problem I help solve, how the coaching works, what is included, what is not included, and how a client takes the next step."</div>
    </section>

    <section class="section" id="sources">
      <h2>Reference Links Used</h2>
      <p class="section-intro">These sources were used to strengthen the ethics, coaching standards, and earnings-claim caution inside this module.</p>
      <ul>
        <li><a href="https://coachingfederation.org/resource/icf-core-competencies/" target="_blank" rel="noopener">International Coaching Federation: Core Competencies</a></li>
        <li><a href="https://coachingfederation.org/credentialing/coaching-ethics/icf-code-of-ethics/" target="_blank" rel="noopener">International Coaching Federation: Code of Ethics</a></li>
        <li><a href="https://consumer.ftc.gov/node/298538" target="_blank" rel="noopener">FTC: deceptive money-making claims notice</a></li>
        <li><a href="https://www.ftc.gov/news-events/news/press-releases/2025/01/ftc-proposes-rule-changes-new-rule-deter-deceptive-earnings-claims-multilevel-marketers-money-making" target="_blank" rel="noopener">FTC: proposed rule changes on earnings claims and business opportunities</a></li>
        <li><a href="https://consumer.ftc.gov/ftc-sends-third-round-refunds-people-who-lost-money-business-coaching-scam" target="_blank" rel="noopener">FTC: business coaching scam refund example</a></li>
      </ul>
    </section>

    <p class="footer">
      <a class="button-link secondary" href="#top">Back to top</a>
      <br /><br />
      The Creator Plug Academy - Online Coaching Business - April 2026
    </p>
  </main>
  <script>
    document.querySelectorAll("[data-copy-target]").forEach(function(button) {
      button.addEventListener("click", function() {
        var target = document.getElementById(button.getAttribute("data-copy-target"));
        if (!target) return;
        var text = target.innerText;
        var copyText = function() {
          var textArea = document.createElement("textarea");
          textArea.value = text;
          textArea.setAttribute("readonly", "");
          textArea.style.position = "fixed";
          textArea.style.left = "-9999px";
          document.body.appendChild(textArea);
          textArea.select();
          document.execCommand("copy");
          document.body.removeChild(textArea);
        };
        var copied = navigator.clipboard && window.isSecureContext
          ? navigator.clipboard.writeText(text)
          : new Promise(function(resolve) {
              copyText();
              resolve();
            });
        copied.then(function() {
          var original = button.innerText;
          button.innerText = "Copied";
          setTimeout(function() { button.innerText = original; }, 1600);
        });
      });
    });
  </script>
</body>
</html>
