<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="A practical, beginner-friendly .NET and ASP.NET Core learning guide with examples, interview questions, quizzes and a study tracker.">
<title>.NET Learning Hub | From React Developer to .NET Backend</title>
<style>
:root{--bg:#f5f7fb;--panel:#fff;--ink:#172033;--muted:#627089;--line:#e3e8f1;--brand:#6558d3;--brand2:#4034a8;--soft:#eeecff;--code:#111827;--green:#13845b;--amber:#9a6200;--shadow:0 8px 28px rgba(30,42,75,.07)}
[data-theme="dark"]{--bg:#101522;--panel:#192235;--ink:#edf2ff;--muted:#aab6cc;--line:#2d3a52;--brand:#a69cff;--brand2:#c1baff;--soft:#2a2850;--code:#090e18;--green:#69d7a7;--amber:#ffd078;--shadow:0 8px 28px rgba(0,0,0,.2)}
*{box-sizing:border-box}html{scroll-behavior:smooth;scroll-padding-top:82px}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.7 system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif}a{color:var(--brand);text-decoration:none}a:hover{text-decoration:underline}button,input{font:inherit}.top{position:sticky;top:0;z-index:10;background:var(--panel);border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:12px max(18px,calc((100% - 1380px)/2));gap:14px}.logo{font-weight:800;letter-spacing:-.4px}.logo span{color:var(--brand)}.actions{display:flex;gap:8px;align-items:center}.btn{border:1px solid var(--line);background:var(--panel);color:var(--ink);padding:8px 12px;border-radius:9px;cursor:pointer}.btn.primary{background:var(--brand);color:white;border-color:var(--brand)}.layout{max-width:1380px;margin:auto;display:grid;grid-template-columns:270px minmax(0,1fr);gap:24px;padding:24px 18px}.sidebar{position:sticky;top:75px;height:calc(100vh - 95px);overflow:auto;background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:16px}.sidebar h3{font-size:13px;text-transform:uppercase;letter-spacing:1px;color:var(--muted);margin:5px 0 10px}.nav a{display:block;padding:7px 9px;border-radius:7px;color:var(--muted);font-size:13px}.nav a:hover,.nav a.active{background:var(--soft);color:var(--brand);text-decoration:none}.progress-wrap{margin:12px 0 18px}.progress-label{display:flex;justify-content:space-between;font-size:12px;color:var(--muted)}.progress{height:8px;background:var(--line);border-radius:20px;overflow:hidden;margin-top:6px}.progress>div{height:100%;width:0;background:var(--brand);transition:width .2s}.content{min-width:0}.hero{background:linear-gradient(125deg,#29225f,#6558d3 58%,#8c7ff0);color:#fff;border-radius:18px;padding:34px;box-shadow:var(--shadow)}.hero h1{font-size:clamp(28px,4vw,44px);line-height:1.15;margin:0 0 12px}.hero p{max-width:760px;color:#e9e7ff}.pills{display:flex;gap:8px;flex-wrap:wrap;margin-top:18px}.pill{font-size:12px;border:1px solid #ffffff55;background:#ffffff18;padding:5px 10px;border-radius:30px}.hero .btn{background:#fff;color:#332b82;border:0;margin-top:18px}.section{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:24px;margin-top:20px;box-shadow:var(--shadow)}h2{font-size:25px;line-height:1.3;margin:0 0 12px}h3{font-size:18px;margin:22px 0 8px}h4{font-size:15px;margin:16px 0 6px}.eyebrow{color:var(--brand);font-size:12px;font-weight:800;text-transform:uppercase;letter-spacing:1px}.muted{color:var(--muted)}.callout{padding:13px 16px;border-left:4px solid var(--brand);background:var(--soft);border-radius:7px;margin:14px 0}.good{border-color:var(--green)}.warn{border-color:var(--amber)}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:12px}.mini{border:1px solid var(--line);border-radius:10px;padding:14px;background:var(--panel)}.mini strong{display:block;margin-bottom:4px}.table-wrap{overflow-x:auto}table{width:100%;border-collapse:collapse;font-size:14px;margin:12px 0}th,td{text-align:left;padding:10px;border-bottom:1px solid var(--line);vertical-align:top}th{background:var(--soft);color:var(--ink)}code{font-family:Consolas,Monaco,monospace;background:var(--soft);padding:2px 5px;border-radius:4px}pre{position:relative;overflow:auto;background:var(--code);color:#e5e7eb;padding:17px;border-radius:10px;font:13px/1.6 Consolas,Monaco,monospace}pre code{background:none;padding:0;color:inherit}.copy{position:absolute;right:8px;top:8px;background:#30394b;color:#fff;border:0;padding:5px 9px;border-radius:6px;cursor:pointer;font-size:11px}.checklist{list-style:none;padding:0}.checklist li{padding:7px 0;border-bottom:1px dashed var(--line)}.checklist input{margin-right:9px;accent-color:var(--brand)}details{border:1px solid var(--line);border-radius:9px;padding:12px 14px;margin:10px 0}summary{cursor:pointer;font-weight:650}details p{margin-bottom:2px}.quiz-q{padding:13px 0;border-bottom:1px solid var(--line)}.quiz-q label{display:block;margin:5px 0;color:var(--muted);cursor:pointer}.result{font-weight:700;margin-top:12px}.search{width:100%;padding:9px;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--ink);margin:7px 0 12px}.footer{text-align:center;color:var(--muted);padding:28px;font-size:13px}.tag{font-size:11px;color:var(--green);font-weight:700}.two{display:grid;grid-template-columns:1fr 1fr;gap:14px}.small{font-size:13px}
@media(max-width:850px){.layout{grid-template-columns:1fr}.sidebar{position:static;height:auto}.nav{display:grid;grid-template-columns:repeat(2,minmax(0,1fr))}.hero{padding:25px}.two{grid-template-columns:1fr}}
@media print{.top,.sidebar,.actions,.copy,.hero .btn{display:none!important}.layout{display:block;padding:0}.section,.hero{box-shadow:none;break-inside:avoid}.hero{background:#eee;color:#111}.hero p{color:#333}body{background:white;color:#111}}
</style>
</head>
<body>
<header class="top">
  <div class="logo">.NET <span>Learning Hub</span></div>
  <div class="actions"><button class="btn" id="themeBtn">☾ Theme</button><button class="btn" onclick="window.print()">Print / Save PDF</button><a class="btn primary" href="https://github.com/yogeshshingare8-commits/dot-net-learning" target="_blank" rel="noopener">GitHub repo ↗</a></div>
</header>
<div class="layout">
<aside class="sidebar">
  <div class="progress-wrap"><div class="progress-label"><span>Your learning progress</span><strong id="progressText">0%</strong></div><div class="progress"><div id="progressBar"></div></div><p class="small muted">Tick topics as you complete them. Progress is saved in this browser.</p></div>
  <input class="search" id="navSearch" placeholder="Search topics…">
  <h3>Learning path</h3>
  <nav class="nav" id="nav">
    <a href="#start">Start here</a><a href="#bigpicture">Big picture</a><a href="#terminology">.NET terminology</a><a href="#versions">Versions & support</a><a href="#visualstudio">Visual Studio versions</a><a href="#runtime">SDK, CLR & runtime</a><a href="#csharp">C# fundamentals</a><a href="#oop">OOP concepts</a><a href="#webapi">ASP.NET Core Web API</a><a href="#request">Request pipeline</a><a href="#di">Dependency injection</a><a href="#data">Database & EF Core</a><a href="#security">Authentication & security</a><a href="#testing">Testing & debugging</a><a href="#architecture">Architecture & performance</a><a href="#project">Hands-on project</a><a href="#interview">Interview questions</a><a href="#quiz">Knowledge check</a><a href="#plan">30-day plan</a><a href="#references">Official references</a>
  </nav>
</aside>
<main class="content">
<section class="hero" id="start">
  <div class="eyebrow" style="color:#d8d3ff">A practical .NET backend course</div>
  <h1>Learn .NET from basics.<br>Build APIs. Crack interviews.</h1>
  <p>A simple, structured guide for a React / JavaScript developer moving into C# and ASP.NET Core. Learn one concept at a time, compare it with what you already know, write code, and practise explaining it in interviews.</p>
  <div class="pills"><span class="pill">Beginner to interview-ready</span><span class="pill">React ↔ .NET comparisons</span><span class="pill">Examples + exercises</span><span class="pill">Self-paced tracker</span></div>
  <button class="btn" onclick="document.querySelector('#bigpicture').scrollIntoView()">Start learning ↓</button>
</section>

<section class="section">
 <div class="grid">
  <div class="mini"><strong>Suggested daily time</strong>60–90 minutes</div>
  <div class="mini"><strong>Learning method</strong>Understand → code → explain → revise</div>
  <div class="mini"><strong>Interview target</strong>Senior .NET / full-stack backend discussions</div>
  <div class="mini"><strong>Prerequisite</strong>Your JavaScript and React knowledge</div>
 </div>
 <div class="callout good"><strong>How to use this page:</strong> Read a section, run the code in a small project, answer the interview question without looking, then tick the topic in the sidebar. Do not try to memorise definitions without understanding the flow.</div>
</section>

<section class="section" id="bigpicture">
 <div class="eyebrow">01 · Foundation</div><h2>Big picture: how a web application works</h2>
 <p>Think of a shopping or banking application. The browser displays the screen. A backend receives requests, applies business rules, talks to a database, and returns data.</p>
 <div class="callout"><strong>Typical architecture</strong><br>React UI → HTTP request → ASP.NET Core Web API → service/business logic → Entity Framework Core → SQL Server → JSON response → React UI</div>
 <div class="grid">
  <div class="mini"><strong>Frontend — React</strong>Shows forms, tables, buttons and pages. Calls APIs using fetch or Axios.</div>
  <div class="mini"><strong>Backend — ASP.NET Core</strong>Validates requests, applies rules, checks permissions and returns responses.</div>
  <div class="mini"><strong>Database — SQL Server</strong>Stores users, accounts, transactions and other persistent information.</div>
 </div>
 <h3>Example: get customer details</h3>
 <ol><li>User opens a customer page in React.</li><li>React sends <code>GET /api/customers/10</code>.</li><li>ASP.NET Core routes the request to an endpoint/controller.</li><li>Controller calls a service; service retrieves customer data through a repository/EF Core.</li><li>Backend returns JSON with an HTTP status code.</li><li>React reads the JSON and renders the page.</li></ol>
 <p><strong>Interview answer:</strong> “The frontend communicates with the backend over HTTP. ASP.NET Core exposes REST APIs, handles validation and business logic, accesses data through EF Core, and returns JSON with appropriate HTTP status codes.”</p>
</section>

<section class="section" id="terminology">
 <div class="eyebrow">02 · Understand the names</div><h2>.NET vs .NET Framework vs .NET Core vs ASP.NET Core</h2>
 <p><strong>.NET</strong> is Microsoft's development platform. It provides a runtime, libraries, tools and languages such as C#.</p>
 <div class="table-wrap"><table><thead><tr><th>Name</th><th>Simple meaning</th><th>When / why used</th></tr></thead><tbody>
 <tr><td><strong>.NET Framework</strong></td><td>Older Windows-focused .NET platform.</td><td>Maintaining older enterprise apps, Web Forms, older ASP.NET MVC and Windows applications.</td></tr>
 <tr><td><strong>.NET Core</strong></td><td>Modern, open-source, cross-platform redesign.</td><td>Started with .NET Core 1.0; modernised deployment and cross-platform development.</td></tr>
 <tr><td><strong>.NET 5 and later</strong></td><td>The unified modern platform. The word “Core” was dropped from the platform name.</td><td>Recommended platform for most new .NET applications.</td></tr>
 <tr><td><strong>ASP.NET</strong></td><td>Web development framework on older .NET Framework.</td><td>Legacy web applications.</td></tr>
 <tr><td><strong>ASP.NET Core</strong></td><td>Modern web framework built on modern .NET.</td><td>REST APIs, web apps, real-time apps and microservices.</td></tr>
 <tr><td><strong>EF Core</strong></td><td>Object-relational mapper (ORM).</td><td>Maps C# objects to database tables and helps query/update data.</td></tr>
 </tbody></table></div>
 <div class="callout warn"><strong>Important interview distinction:</strong> .NET is the platform; C# is a programming language; ASP.NET Core is the web framework; EF Core is a data-access ORM. They are related, but they are not interchangeable names.</div>
 <h3>Quick analogy with JavaScript</h3>
 <div class="table-wrap"><table><tr><th>.NET world</th><th>Familiar JavaScript comparison</th></tr><tr><td>C#</td><td>JavaScript / TypeScript language</td></tr><tr><td>.NET runtime</td><td>Node.js runtime / V8 execution environment (conceptual comparison)</td></tr><tr><td>ASP.NET Core</td><td>Express / Fastify / NestJS web backend framework</td></tr><tr><td>NuGet</td><td>npm package manager</td></tr><tr><td>EF Core</td><td>Prisma / Sequelize / TypeORM (ORM concept)</td></tr><tr><td>Visual Studio</td><td>VS Code / full IDE experience</td></tr></table></div>
</section>

<section class="section" id="versions">
 <div class="eyebrow">03 · Versions</div><h2>.NET version history and support</h2>
 <p>.NET Core 3.1 was followed by .NET 5. Microsoft unified the naming, so modern releases are called .NET 5, .NET 6, .NET 7 and so on. There was no .NET Core 4 because Microsoft avoided confusion with .NET Framework 4.x.</p>
 <div class="table-wrap"><table><thead><tr><th>Version</th><th>Release generation</th><th>Support note as of Dec 2026</th></tr></thead><tbody>
 <tr><td>.NET Core 3.1</td><td>2019</td><td>End of support</td></tr><tr><td>.NET 5</td><td>2020</td><td>End of support</td></tr><tr><td>.NET 6</td><td>2021 · LTS</td><td>End of support</td></tr><tr><td>.NET 7</td><td>2022 · STS</td><td>End of support</td></tr><tr><td>.NET 8</td><td>2023 · LTS</td><td>Support ended Nov 2026</td></tr><tr><td>.NET 9</td><td>2024 · STS</td><td>Support ended Nov 2026</td></tr><tr><td><strong>.NET 10</strong></td><td>2025 · LTS</td><td><span class="tag">Supported LTS</span> · through Nov 2028</td></tr><tr><td><strong>.NET 11</strong></td><td>2026 · STS</td><td><span class="tag">Supported STS</span> · through Nov 2028</td></tr>
 </tbody></table></div>
 <h3>What is LTS and STS?</h3>
 <div class="grid"><div class="mini"><strong>LTS — Long Term Support</strong>Longer support window (normally 3 years). Often preferred by enterprises that value stability and predictable upgrades.</div><div class="mini"><strong>STS — Standard Term Support</strong>Shorter support window (normally 2 years). Useful for teams that want newer features and can upgrade more frequently.</div></div>
 <p class="muted small">Always check Microsoft's live support policy before selecting a version for a new project. Support dates can change according to Microsoft's lifecycle policy.</p>
 <h3>How does a project choose its .NET version?</h3>
 <p>Open the project’s <code>.csproj</code> file. The target framework tells the SDK which .NET target to build for.</p>
 <pre><code>&lt;Project Sdk="Microsoft.NET.Sdk.Web"&gt;
  &lt;PropertyGroup&gt;
    &lt;TargetFramework&gt;net10.0&lt;/TargetFramework&gt;
    &lt;Nullable&gt;enable&lt;/Nullable&gt;
    &lt;ImplicitUsings&gt;enable&lt;/ImplicitUsings&gt;
  &lt;/PropertyGroup&gt;
&lt;/Project&gt;</code></pre>
 <p><code>net10.0</code> targets .NET 10. Older .NET Framework projects commonly use target monikers such as <code>net48</code>.</p>
</section>

<section class="section" id="visualstudio">
 <div class="eyebrow">04 · Tools</div><h2>Visual Studio 9, 10, 2019, 2022 — what do these numbers mean?</h2>
 <p>Visual Studio is an IDE (Integrated Development Environment): an application for writing, running, debugging and managing code. The “9.0”, “10.0” names are internal product version numbers, not .NET runtime versions.</p>
 <div class="table-wrap"><table><tr><th>Visual Studio product</th><th>Internal version</th></tr><tr><td>Visual Studio 2008</td><td>9.0</td></tr><tr><td>Visual Studio 2010</td><td>10.0</td></tr><tr><td>Visual Studio 2012</td><td>11.0</td></tr><tr><td>Visual Studio 2013</td><td>12.0</td></tr><tr><td>Visual Studio 2015</td><td>14.0 (13 skipped)</td></tr><tr><td>Visual Studio 2017</td><td>15.0</td></tr><tr><td>Visual Studio 2019</td><td>16.0</td></tr><tr><td>Visual Studio 2022</td><td>17.0</td></tr><tr><td>Visual Studio 2026</td><td>18.0</td></tr></table></div>
 <div class="callout"><strong>Do not confuse:</strong> Visual Studio 2022 (IDE version 17) is not .NET 7 or .NET 17. IDE versions and .NET runtime versions are separate release tracks.</div>
 <p>Visual Studio, Visual Studio Code and the .NET CLI are different tools. Visual Studio is a full IDE; VS Code is a lightweight editor with extensions; the CLI lets you create/build/run projects from a terminal.</p>
</section>

<section class="section" id="runtime">
 <div class="eyebrow">05 · Under the hood</div><h2>SDK, runtime, CLR, IL, JIT and garbage collection</h2>
 <div class="grid"><div class="mini"><strong>.NET SDK</strong>Developer tools to create, build, test and publish applications.</div><div class="mini"><strong>.NET Runtime</strong>Environment and libraries needed to execute an application.</div><div class="mini"><strong>CLR</strong>Common Language Runtime: manages execution, memory, exceptions, type safety and more.</div><div class="mini"><strong>IL / CIL</strong>Intermediate Language generated by the C# compiler.</div><div class="mini"><strong>JIT</strong>Just-In-Time compiler translates IL into native machine instructions during execution.</div><div class="mini"><strong>Garbage Collector</strong>Automatically reclaims memory occupied by objects that are no longer reachable.</div></div>
 <h3>What happens when C# code runs?</h3>
 <pre><code>Program.cs (C# source)
        ↓ C# compiler
Intermediate Language (IL) + metadata
        ↓ .NET runtime loads the application
JIT compiles methods to native machine code
        ↓
CPU executes the instructions</code></pre>
 <p><strong>SDK vs runtime:</strong> You need the SDK to develop/build. A deployed application may need only the appropriate runtime, unless it is published as self-contained.</p>
 <h3>Useful commands</h3>
 <pre><code>dotnet --version          # SDK selected in this folder
dotnet --info             # SDK/runtime environment details
dotnet --list-sdks        # Installed SDKs
dotnet --list-runtimes    # Installed runtimes
dotnet new webapi         # Create a Web API project
dotnet build              # Compile the project
dotnet run                # Build and run locally
dotnet test               # Run tests
dotnet publish -c Release # Prepare deployment output</code></pre>
</section>

<section class="section" id="csharp">
 <div class="eyebrow">06 · C# language</div><h2>C# fundamentals — learn the language first</h2>
 <p>C# (pronounced “C-sharp”) is a strongly typed, object-oriented language commonly used with .NET. The syntax will feel familiar if you know TypeScript, but C# has its own type system and runtime behaviour.</p>
 <h3>Variables and types</h3>
 <pre><code>string customerName = "Aadya";
int age = 3;
decimal accountBalance = 1250.75m;
bool isActive = true;
DateTime createdAt = DateTime.UtcNow;</code></pre>
 <p><code>string</code> stores text, <code>int</code> whole numbers, <code>decimal</code> is commonly used for money, <code>bool</code> true/false, and <code>DateTime</code> date/time. The <code>m</code> suffix makes the decimal literal a decimal value.</p>
 <h3>var, const and nullable types</h3>
 <pre><code>var city = "Pune";             // compiler infers string
const int maxRetries = 3;      // compile-time constant
string? middleName = null;     // nullable reference (when nullable enabled)
int? optionalAge = null;       // nullable value type</code></pre>
 <p><code>var</code> does not mean JavaScript's dynamic <code>var</code>; C# still determines a static type at compile time. <code>string?</code> communicates that null is allowed when nullable reference types are enabled.</p>
 <h3>Conditions, loops and methods</h3>
 <pre><code>int GetDiscount(int amount)
{
    if (amount >= 5000)
        return 10;

    return 0;
}

for (int i = 0; i &lt; 3; i++)
{
    Console.WriteLine(i);
}</code></pre>
 <h3>Value types and reference types</h3>
 <p><strong>Value types</strong> (for example <code>int</code>, <code>bool</code>, <code>decimal</code>, <code>DateTime</code> and <code>struct</code>) hold their value directly. Assigning one value-type variable to another copies the value. <strong>Reference types</strong> (for example <code>class</code>, <code>string</code>, arrays and lists) hold a reference to an object. Assigning a reference copies the reference, so both variables can refer to the same object.</p>
 <pre><code>int first = 10;
int second = first;
second = 20;                 // first is still 10

var firstList = new List&lt;int&gt; { 1, 2 };
var secondList = firstList;  // both refer to the same list
secondList.Add(3);           // firstList now also contains 3</code></pre>
 <h3>Properties, access modifiers and static</h3>
 <pre><code>public class Employee
{
    public int Id { get; set; }              // public property
    private decimal salary;                  // only this class can access
    public string Department { get; private set; }

    public Employee(decimal salary)
    {
        this.salary = salary;
        Department = "Engineering";
    }

    public decimal GetSalary() =&gt; salary;
    public static string CompanyName =&gt; "Example Ltd";
}</code></pre>
 <p><code>public</code> is accessible from other code; <code>private</code> only inside the declaring type; <code>protected</code> inside the type and derived types; <code>internal</code> inside the same assembly. <code>static</code> belongs to the type itself, not to an individual object. A property provides controlled access to data through <code>get</code> and <code>set</code>.</p>
 <h3>Collections, LINQ and async/await</h3>
 <pre><code>var names = new List&lt;string&gt; { "Asha", "Yogesh", "Ravi" };

var filteredNames = names
    .Where(name =&gt; name.StartsWith("A"))
    .OrderBy(name =&gt; name)
    .ToList();

public async Task&lt;string&gt; GetMessageAsync()
{
    await Task.Delay(500);
    return "Completed";
}</code></pre>
 <p><strong>LINQ</strong> means Language Integrated Query. <code>Where</code> filters, <code>Select</code> transforms, <code>OrderBy</code> sorts, and <code>GroupBy</code> groups. <code>Task&lt;T&gt;</code> represents an asynchronous operation that will produce a value of type T. <code>await</code> waits without blocking the request thread while I/O is in progress.</p>
 <h3>Exception handling</h3>
 <pre><code>try
{
    int number = int.Parse("abc");
}
catch (FormatException ex)
{
    Console.WriteLine($"Invalid number: {ex.Message}");
}
finally
{
    Console.WriteLine("This runs whether an exception happened or not.");
}</code></pre>
 <p>Use <code>try</code> for code that may fail, <code>catch</code> to handle a specific exception, and <code>finally</code> for cleanup. Prefer catching exceptions you can meaningfully handle; do not silently swallow errors.</p>
 <div class="callout"><strong>JavaScript comparison:</strong> <code>Promise&lt;T&gt;</code> is conceptually similar to C# <code>Task&lt;T&gt;</code>; <code>async/await</code> syntax is similar, but C# is statically typed. C# <code>List&lt;T&gt;</code> is similar to a typed array/list, and LINQ is similar in spirit to JavaScript array methods such as <code>filter</code>, <code>map</code> and <code>sort</code>.</div>
 <h3>Practice tasks</h3><ul class="checklist"><li><label><input type="checkbox" class="task">Create a method that returns the largest of three integers.</label></li><li><label><input type="checkbox" class="task">Filter a list of employees by salary using LINQ.</label></li><li><label><input type="checkbox" class="task">Write an async method that calls an HTTP endpoint.</label></li><li><label><input type="checkbox" class="task">Explain the difference between int and int?.</label></li></ul>
</section>

<section class="section" id="oop">
 <div class="eyebrow">07 · Object-oriented programming</div><h2>OOP concepts in C#</h2>
 <p>OOP (Object-Oriented Programming) is a way to organise software around <strong>objects</strong>. An object combines data (state/properties) and actions (methods). A <strong>class</strong> is the blueprint; an object is an actual instance created from that blueprint.</p>
 <div class="grid"><div class="mini"><strong>1. Encapsulation</strong>Keep data and the methods that work on it together. Hide internal data and expose safe operations. Example: do not let any caller set an account balance to an invalid value.</div><div class="mini"><strong>2. Inheritance</strong>A child class reuses or extends a parent class. Example: <code>Car : Vehicle</code>. Use it for a genuine “is-a” relationship, not just to share code.</div><div class="mini"><strong>3. Polymorphism</strong>The same base type or interface can represent different implementations. Example: <code>INotificationSender</code> can be an EmailSender or SmsSender.</div><div class="mini"><strong>4. Abstraction</strong>Show the essential operation and hide implementation details. A caller uses <code>Pay()</code> without needing to know the payment gateway's internal steps.</div></div>
 <h3>1. Encapsulation — protect object state</h3>
 <pre><code>public class BankAccount
{
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount)
    {
        if (amount &lt;= 0) throw new ArgumentException("Amount must be positive");
        Balance += amount;
    }
}</code></pre>
 <p>The caller can read <code>Balance</code> but cannot directly assign it. It must use <code>Deposit</code>, where validation is performed. This protects the object's rules.</p>
 <h3>2. Inheritance — reuse and extend</h3>
 <pre><code>public class Vehicle
{
    public void Start() =&gt; Console.WriteLine("Vehicle started");
}

public class Car : Vehicle
{
    public void OpenBoot() =&gt; Console.WriteLine("Boot opened");
}

var car = new Car();
car.Start();       // inherited method
car.OpenBoot();    // Car-specific method</code></pre>
 <h3>3. Polymorphism — same call, different behaviour</h3>
 <pre><code>public class Animal
{
    public virtual void Speak() =&gt; Console.WriteLine("Animal sound");
}
public class Dog : Animal
{
    public override void Speak() =&gt; Console.WriteLine("Woof");
}
public class Cat : Animal
{
    public override void Speak() =&gt; Console.WriteLine("Meow");
}

List&lt;Animal&gt; animals = new() { new Dog(), new Cat() };
foreach (Animal animal in animals) animal.Speak();
// Output: Woof, then Meow</code></pre>
 <p><code>virtual</code> allows a derived class to replace behaviour; <code>override</code> supplies that replacement. The variable is typed as <code>Animal</code>, but the actual object decides which overridden method runs (runtime polymorphism).</p>
 <h3>4. Abstraction — contract without exposing details</h3>
 <pre><code>public interface IPaymentService
{
    Task PayAsync(decimal amount);
}

public class CardPaymentService : IPaymentService
{
    public Task PayAsync(decimal amount)
    {
        Console.WriteLine($"Paying {amount} by card");
        return Task.CompletedTask;
    }
}</code></pre>
 <p>The application depends on <code>IPaymentService</code>, not on the details of card processing. Another implementation (UPI, for example) can be substituted without changing the caller.</p>
 <h3>Class, object, property and constructor</h3>
 <pre><code>public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; }

    public Customer(int id, string name)
    {
        Id = id;
        Name = name;
    }
}

var customer = new Customer(10, "Yogesh");</code></pre>
 <h3>Interface vs abstract class</h3>
 <div class="table-wrap"><table><tr><th>Interface</th><th>Abstract class</th></tr><tr><td>Defines a contract/capabilities.</td><td>Defines a common base with shared state and/or behaviour.</td></tr><tr><td>A class can implement multiple interfaces.</td><td>A class can inherit from only one direct base class.</td></tr><tr><td>Good for loose coupling and dependency injection.</td><td>Good when related classes genuinely share implementation or state.</td></tr></table></div>
 <p><strong>Easy example:</strong> <code>IFlyable</code> is a capability that a bird and an aircraft can both implement. <code>Animal</code> can be an abstract base class for Dog and Cat because they are both animals and may share common state/behaviour.</p>
 <pre><code>public interface IEmailSender
{
    Task SendAsync(string to, string message);
}

public class EmailSender : IEmailSender
{
    public Task SendAsync(string to, string message)
    {
        Console.WriteLine($"Sending to {to}");
        return Task.CompletedTask;
    }
}</code></pre>
 <p><strong>Interview tip:</strong> Be ready to explain interface-based dependency injection and why it makes code easier to test and replace.</p>
</section>

<section class="section" id="webapi">
 <div class="eyebrow">08 · Web development</div><h2>ASP.NET Core and Web API</h2>
 <p>ASP.NET Core is the modern framework for building web apps and APIs on .NET. A Web API usually returns data such as JSON rather than rendering an HTML page.</p>
 <h3>MVC vs Web API vs Minimal API</h3>
 <div class="table-wrap"><table><tr><th>Style</th><th>What it does</th><th>Typical use</th></tr><tr><td>MVC</td><td>Model–View–Controller pattern; can return HTML views.</td><td>Server-rendered websites.</td></tr><tr><td>Web API controllers</td><td>Controller actions return HTTP responses/data.</td><td>React/mobile clients consuming REST APIs.</td></tr><tr><td>Minimal APIs</td><td>Define routes directly with lightweight handlers.</td><td>Small services, microservices and simple APIs.</td></tr></table></div>
 <h3>Create and run a project</h3>
 <pre><code>dotnet new webapi -n LearningApi
cd LearningApi
dotnet run</code></pre>
 <h3>Simple controller example</h3>
 <pre><code>using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class CustomersController : ControllerBase
{
    [HttpGet("{id:int}")]
    public IActionResult GetById(int id)
    {
        if (id &lt;= 0)
            return BadRequest("Id must be positive.");

        var customer = new { Id = id, Name = "Yogesh" };
        return Ok(customer);
    }
}</code></pre>
 <p>For <code>GET /api/customers/10</code>, the route binds <code>id = 10</code>. The response is HTTP 200 with JSON. For an invalid ID, it returns HTTP 400.</p>
 <h3>Common HTTP methods and status codes</h3>
 <div class="table-wrap"><table><tr><th>Method</th><th>Typical purpose</th><th>Example</th></tr><tr><td>GET</td><td>Read data</td><td><code>GET /api/customers</code></td></tr><tr><td>POST</td><td>Create a resource</td><td><code>POST /api/customers</code></td></tr><tr><td>PUT</td><td>Replace/update a resource</td><td><code>PUT /api/customers/10</code></td></tr><tr><td>PATCH</td><td>Partially update</td><td><code>PATCH /api/customers/10</code></td></tr><tr><td>DELETE</td><td>Delete a resource</td><td><code>DELETE /api/customers/10</code></td></tr></table></div>
 <h3>HTTP status codes — understand the meaning and when to return them</h3>
 <p>An HTTP status code is a three-digit number in the response that tells the client whether the request succeeded or why it failed. The first digit gives the broad category: <strong>2xx = success</strong>, <strong>4xx = client/request problem</strong>, and <strong>5xx = server problem</strong>.</p>
 <div class="table-wrap"><table><tr><th>Code</th><th>Meaning</th><th>When to use it</th><th>Example</th></tr>
 <tr><td><strong>200 OK</strong></td><td>Request succeeded.</td><td>Successful GET, or an update that returns a response body.</td><td>GET customer 10 returns customer JSON.</td></tr>
 <tr><td><strong>201 Created</strong></td><td>A new resource was created.</td><td>Usually after a successful POST. Ideally include a Location header pointing to the new resource.</td><td>POST creates customer 25; response identifies <code>/api/customers/25</code>.</td></tr>
 <tr><td><strong>204 No Content</strong></td><td>Request succeeded; there is no response body.</td><td>Common for successful DELETE or an update that has nothing to return.</td><td>DELETE customer 10 succeeds; response has no JSON body.</td></tr>
 <tr><td><strong>400 Bad Request</strong></td><td>Request is invalid.</td><td>Invalid input, malformed request, failed validation, or invalid parameter.</td><td>Age is negative or required name is missing.</td></tr>
 <tr><td><strong>401 Unauthorized</strong></td><td>Authentication is missing or invalid.</td><td>User is not signed in, token is missing, expired or invalid. Despite the name, think “not authenticated”.</td><td>API requires a bearer token but none was sent.</td></tr>
 <tr><td><strong>403 Forbidden</strong></td><td>User is authenticated but not allowed.</td><td>Identity is known, but the user lacks the required role, permission or policy.</td><td>Logged-in user without Admin permission tries to delete a user.</td></tr>
 <tr><td><strong>404 Not Found</strong></td><td>Requested resource or route was not found.</td><td>Record does not exist, or endpoint URL is incorrect.</td><td>GET customer 999 when no such customer exists.</td></tr>
 <tr><td><strong>409 Conflict</strong></td><td>Request conflicts with the current state of the resource.</td><td>Duplicate unique value, concurrency conflict, or invalid state transition.</td><td>Creating a user with an email address that already exists.</td></tr>
 <tr><td><strong>500 Internal Server Error</strong></td><td>Unexpected server-side failure.</td><td>Unhandled exception or unexpected backend failure. Do not expose stack traces or secrets to clients.</td><td>Unexpected database or application error not handled by the API.</td></tr>
 </table></div>
 <div class="callout"><strong>Important interview distinction:</strong> 401 = “Who are you? Please authenticate.” 403 = “I know who you are, but you are not permitted to do this.” 400 = “Your request/input is invalid.” 404 = “The requested resource was not found.” 409 = “Your request conflicts with the resource's current state.”</div>
 <h3>Action methods and result types in ASP.NET Core</h3>
 <p>A controller <strong>action</strong> is a public method that handles an HTTP request. For example, <code>GetById</code> is an action. The action's return type describes what kind of HTTP response it can send to the caller.</p>
 <h4>Common helper methods</h4>
 <div class="table-wrap"><table><tr><th>Method</th><th>Response</th><th>Typical use</th></tr><tr><td><code>Ok(data)</code></td><td>200 + response body</td><td>Return retrieved or updated data.</td></tr><tr><td><code>CreatedAtAction(...)</code></td><td>201 + Location header + body</td><td>Return newly created resource.</td></tr><tr><td><code>NoContent()</code></td><td>204, no body</td><td>Successful delete/update with no response data.</td></tr><tr><td><code>BadRequest(error)</code></td><td>400</td><td>Invalid input.</td></tr><tr><td><code>Unauthorized()</code></td><td>401</td><td>Authentication is missing/invalid.</td></tr><tr><td><code>Forbid()</code></td><td>403</td><td>Authenticated user lacks permission.</td></tr><tr><td><code>NotFound()</code></td><td>404</td><td>Resource does not exist.</td></tr><tr><td><code>Conflict(error)</code></td><td>409</td><td>Duplicate or state conflict.</td></tr><tr><td><code>StatusCode(500)</code></td><td>500</td><td>Explicit status response; normally use centralized exception handling for unexpected errors.</td></tr></table></div>
 <h4>1. IActionResult — when an action can return different response types</h4>
 <pre><code>[HttpGet("{id:int}")]
public IActionResult GetById(int id)
{
    if (id &lt;= 0) return BadRequest("Id must be positive.");

    var customer = FindCustomer(id);
    if (customer is null) return NotFound();

    return Ok(customer);
}</code></pre>
 <p><code>IActionResult</code> is an interface representing an HTTP action result. It is useful when the action may return different outcomes, such as 200, 400 or 404. The compiler does not know one specific response-body type from this return declaration.</p>
 <h4>2. ActionResult&lt;T&gt; — typed response plus HTTP error results</h4>
 <pre><code>[HttpGet("{id:int}")]
public ActionResult&lt;CustomerDto&gt; GetById(int id)
{
    if (id &lt;= 0) return BadRequest("Id must be positive.");

    var customer = FindCustomer(id);
    if (customer is null) return NotFound();

    return customer; // automatically becomes 200 OK with CustomerDto
}</code></pre>
 <p><code>ActionResult&lt;CustomerDto&gt;</code> tells readers and API tooling that the successful response body is a <code>CustomerDto</code>, while still allowing results such as <code>NotFound()</code> and <code>BadRequest()</code>. This is often a good choice for Web API controller actions that return a known DTO on success.</p>
 <h4>3. Specific result types</h4>
 <p>Use a specific type when the action always returns that result kind. For example, <code>OkObjectResult</code> is a concrete result for 200 with an object body, and <code>NoContentResult</code> represents 204. In everyday controller code, helper methods such as <code>Ok()</code> and <code>NoContent()</code> are more readable.</p>
 <h4>4. Full CRUD example — see the status code in each action</h4>
 <pre><code>[ApiController]
[Route("api/[controller]")]
public class CustomersController : ControllerBase
{
    [HttpGet("{id:int}")]
    public ActionResult&lt;CustomerDto&gt; Get(int id)
    {
        var customer = FindCustomer(id);
        if (customer is null) return NotFound();       // 404
        return Ok(customer);                           // 200
    }

    [HttpPost]
    public ActionResult&lt;CustomerDto&gt; Create(CreateCustomerRequest request)
    {
        if (!ModelState.IsValid) return BadRequest(ModelState); // 400
        var created = SaveCustomer(request);
        return CreatedAtAction(nameof(Get),
            new { id = created.Id }, created);         // 201
    }

    [HttpDelete("{id:int}")]
    public IActionResult Delete(int id)
    {
        var deleted = DeleteCustomer(id);
        if (!deleted) return NotFound();               // 404
        return NoContent();                             // 204
    }
}</code></pre>
 <p><em>Learning note:</em> <code>FindCustomer</code>, <code>SaveCustomer</code> and <code>DeleteCustomer</code> above are placeholder methods representing service/database calls. In a real application, inject a service and call it instead of writing database logic inside the controller.</p>
 <h3>Interview-ready explanation</h3>
 <div class="callout"><strong>“What is the difference between IActionResult and ActionResult&lt;T&gt;?”</strong><br><code>IActionResult</code> is used when an action can return different HTTP result types and does not declare a specific success-body type. <code>ActionResult&lt;T&gt;</code> additionally declares the expected success response type, such as <code>CustomerDto</code>, while still allowing error results like NotFound and BadRequest. I generally prefer <code>ActionResult&lt;T&gt;</code> for typed Web API responses.</div>
</section>

<section class="section" id="request">
 <div class="eyebrow">09 · Request lifecycle</div><h2>Program.cs and the HTTP request pipeline</h2>
 <p>In modern ASP.NET Core, <code>Program.cs</code> configures services and middleware, then starts the web application. Middleware components process requests in a defined order.</p>
 <pre><code>var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

app.Run();</code></pre>
 <p>This is a learning example; authentication services and configuration must also be registered when authentication is enabled.</p>
 <h3>What is middleware?</h3>
 <p>Middleware is software arranged in a pipeline. Each component can inspect a request, perform work, call the next component, and inspect or modify the response on the way back.</p>
 <div class="callout"><strong>Example request flow:</strong> Exception handling → HTTPS redirection → routing → CORS (when configured) → authentication → authorization → endpoint/controller → response.</div>
 <p><strong>Interview question:</strong> Why does middleware order matter? Because earlier middleware can short-circuit or transform the request, and later middleware depends on values established by earlier components. For example, authorization needs the authenticated user identity.</p>
</section>

<section class="section" id="di">
 <div class="eyebrow">10 · Application design</div><h2>Dependency Injection (DI) and service lifetimes</h2>
 <p>Dependency Injection means a class receives the objects it depends on instead of creating those dependencies itself. ASP.NET Core includes a built-in DI container.</p>
 <pre><code>public interface ICustomerService
{
    string GetName(int id);
}

public class CustomerService : ICustomerService
{
    public string GetName(int id) => "Yogesh";
}

// Program.cs
builder.Services.AddScoped&lt;ICustomerService, CustomerService&gt;();</code></pre>
 <h3>Three common lifetimes</h3>
 <div class="table-wrap"><table><tr><th>Lifetime</th><th>Meaning</th><th>Common use</th></tr><tr><td>Transient</td><td>New instance each time it is requested.</td><td>Lightweight, stateless services.</td></tr><tr><td>Scoped</td><td>One instance per request scope (typically one HTTP request).</td><td>Business services and EF Core DbContext.</td></tr><tr><td>Singleton</td><td>One instance for the application lifetime.</td><td>Thread-safe shared services and caches.</td></tr></table></div>
 <div class="callout warn"><strong>Important:</strong> Avoid injecting a scoped service directly into a singleton. It can cause lifetime issues. Also, singleton services must be designed for concurrent access.</div>
 <p><strong>React analogy:</strong> DI is not exactly React Context, but both can make shared dependencies available without manually constructing them at every call site.</p>
</section>

<section class="section" id="data">
 <div class="eyebrow">11 · Data access</div><h2>SQL Server, ADO.NET and Entity Framework Core</h2>
 <p>SQL Server is a relational database. EF Core is an ORM: it lets developers work with C# entities and LINQ while EF Core translates supported queries into SQL.</p>
 <h3>Entity and DbContext example</h3>
 <pre><code>public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
}

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions&lt;AppDbContext&gt; options)
        : base(options) { }

    public DbSet&lt;Customer&gt; Customers =&gt; Set&lt;Customer&gt;();
}</code></pre>
 <h3>Query and insert</h3>
 <pre><code>// Read
var customer = await db.Customers
    .FirstOrDefaultAsync(c =&gt; c.Id == id);

// Create
var newCustomer = new Customer { Name = "Aadya" };
db.Customers.Add(newCustomer);
await db.SaveChangesAsync();</code></pre>
 <h3>Important database concepts</h3>
 <ul><li><strong>Migration:</strong> version-controlled schema change generated from model changes.</li><li><strong>DbContext:</strong> session/unit-of-work coordinating entity queries and updates.</li><li><strong>DbSet:</strong> represents a queryable collection of an entity type.</li><li><strong>Tracking:</strong> EF Core tracks changes to entities so SaveChanges can persist them.</li><li><strong>AsNoTracking:</strong> useful for read-only queries where change tracking is not required.</li><li><strong>Transaction:</strong> groups operations so they succeed or fail as a unit.</li><li><strong>Index:</strong> helps database searches/sorts when designed for query patterns.</li></ul>
 <p><strong>Interview distinction:</strong> ADO.NET gives lower-level database access APIs; EF Core is a higher-level ORM. EF Core is productive, while raw SQL/ADO.NET can be appropriate for specialised performance or query needs.</p>
</section>

<section class="section" id="security">
 <div class="eyebrow">12 · Security</div><h2>Authentication, authorization, JWT and CORS</h2>
 <div class="grid"><div class="mini"><strong>Authentication</strong>“Who are you?” Verifies identity, for example by validating a token.</div><div class="mini"><strong>Authorization</strong>“What can you do?” Checks roles, claims or policies for access.</div><div class="mini"><strong>JWT</strong>A signed token format commonly used to carry identity/claims between client and API.</div><div class="mini"><strong>CORS</strong>Browser security mechanism that controls which origins may access a server's resources.</div></div>
 <h3>JWT request flow (simplified)</h3>
 <ol><li>User signs in through an identity provider or authentication endpoint.</li><li>Client receives an access token.</li><li>Client sends it in <code>Authorization: Bearer &lt;token&gt;</code>.</li><li>API validates signature, issuer, audience and expiry.</li><li>Authorization policies determine whether the user may access the endpoint.</li></ol>
 <div class="callout warn">Do not store secrets or production credentials in source code. Use secure configuration/secret stores, HTTPS, least-privilege permissions, token expiry and proper validation. JWT is not automatically encrypted; a signed JWT payload is usually readable by its holder.</div>
</section>

<section class="section" id="testing">
 <div class="eyebrow">13 · Quality</div><h2>Testing, logging and debugging</h2>
 <ul><li><strong>Unit test:</strong> tests one unit of logic, usually isolating dependencies.</li><li><strong>Integration test:</strong> verifies multiple components working together, such as an API and database.</li><li><strong>Mock:</strong> substitute dependency used to control behaviour in a test.</li><li><strong>Logging:</strong> records useful events and diagnostic context at appropriate levels.</li><li><strong>Exception handling:</strong> converts unexpected failures into safe, consistent responses while logging details.</li></ul>
 <h3>Simple xUnit-style test idea</h3>
 <pre><code>public class DiscountService
{
    public int GetDiscount(int amount) => amount >= 5000 ? 10 : 0;
}

public class DiscountServiceTests
{
    [Fact]
    public void GivesTenPercent_WhenAmountIsAtLeast5000()
    {
        var service = new DiscountService();

        var result = service.GetDiscount(5000);

        Assert.Equal(10, result);
    }
}</code></pre>
 <p>In real projects, use a test project, install the required test packages, and run <code>dotnet test</code>. For API integration tests, ASP.NET Core provides <code>WebApplicationFactory</code> support through its testing package.</p>
</section>

<section class="section" id="architecture">
 <div class="eyebrow">14 · Senior-level topics</div><h2>Architecture, performance and production readiness</h2>
 <h3>Common layers</h3>
 <div class="callout"><strong>API / Presentation layer</strong>Handles HTTP, routing, request/response models.<br>↓<br><strong>Application / Service layer</strong>Coordinates use cases and business rules.<br>↓<br><strong>Domain layer</strong>Core business entities and rules (where the architecture uses a domain model).<br>↓<br><strong>Infrastructure layer</strong>Database, external APIs, file storage, messaging and implementation details.</div>
 <p>Not every application needs Clean Architecture or many projects. Choose an architecture that makes boundaries clear without adding unnecessary complexity.</p>
 <h3>Senior interview topics to prepare</h3>
 <ul><li>REST API design, idempotency, pagination, filtering and versioning.</li><li>Async I/O, cancellation tokens, thread safety and avoiding blocking calls.</li><li>Database indexes, query plans, N+1 queries, transactions and connection pooling.</li><li>Caching: in-memory vs distributed cache; invalidation and consistency.</li><li>Resilience: timeouts, retries with backoff, circuit breakers and idempotent operations.</li><li>Observability: structured logs, metrics, traces, correlation IDs and health checks.</li><li>Deployment: environment configuration, containers, CI/CD, secrets and rollback strategy.</li><li>Microservices trade-offs vs a modular monolith; service boundaries and distributed data.</li></ul>
 <h3>Performance checklist</h3>
 <ul class="checklist"><li><label><input type="checkbox" class="task">Use async database and HTTP calls; avoid sync-over-async.</label></li><li><label><input type="checkbox" class="task">Use pagination instead of returning huge collections.</label></li><li><label><input type="checkbox" class="task">Select only required columns and use no-tracking for read-only EF queries where appropriate.</label></li><li><label><input type="checkbox" class="task">Inspect SQL and query plans before adding indexes.</label></li><li><label><input type="checkbox" class="task">Add cancellation tokens to long-running I/O operations.</label></li><li><label><input type="checkbox" class="task">Measure before optimising; monitor latency, errors and resource usage.</label></li></ul>
</section>

<section class="section" id="project">
 <div class="eyebrow">15 · Build something</div><h2>Hands-on project: Customer Management API</h2>
 <p>Build this project incrementally. It will connect the concepts from the course and give you a practical interview discussion.</p>
 <h3>Features</h3>
 <ol><li>Create a .NET Web API project.</li><li>Create Customer entity with Id, Name, Email and CreatedAt.</li><li>Configure SQL Server and EF Core DbContext.</li><li>Implement create, get by ID, list with pagination, update and delete endpoints.</li><li>Move business logic into a service and register it through DI.</li><li>Add request validation and consistent error handling.</li><li>Add authentication and role/policy-based authorization.</li><li>Write unit and integration tests.</li><li>Add structured logging, Swagger/OpenAPI and health checks.</li><li>Publish/deploy the API and document setup in README.</li></ol>
 <h3>Suggested folder structure</h3>
 <pre><code>CustomerManagement/
├── Controllers/
│   └── CustomersController.cs
├── Models/
│   └── Customer.cs
├── DTOs/
│   ├── CreateCustomerRequest.cs
│   └── CustomerResponse.cs
├── Services/
│   ├── ICustomerService.cs
│   └── CustomerService.cs
├── Data/
│   └── AppDbContext.cs
├── Middleware/
├── Program.cs
├── appsettings.json
└── CustomerManagement.csproj</code></pre>
 <p>Start with a single project and clear folders. Split into multiple projects only when the application complexity and team needs justify it.</p>
 <h3>Project completion tracker</h3>
 <ul class="checklist"><li><label><input type="checkbox" class="task">API project created and runs locally.</label></li><li><label><input type="checkbox" class="task">CRUD endpoints work and return correct status codes.</label></li><li><label><input type="checkbox" class="task">Database migrations and EF Core configured.</label></li><li><label><input type="checkbox" class="task">Service layer and dependency injection added.</label></li><li><label><input type="checkbox" class="task">Validation and global exception handling added.</label></li><li><label><input type="checkbox" class="task">Authentication and authorization added.</label></li><li><label><input type="checkbox" class="task">Unit and integration tests pass.</label></li><li><label><input type="checkbox" class="task">README and deployment completed.</label></li></ul>
</section>

<section class="section" id="interview">
 <div class="eyebrow">16 · Interview preparation</div><h2>Interview questions with simple answers</h2>
 <p class="muted">Try answering first. Open each answer to compare. In a senior interview, add a real example, trade-off or production lesson.</p>
 <div id="questions">
 <details><summary>1. What is .NET?</summary><p>.NET is a developer platform that includes a runtime, libraries, SDK tools and language support. It is used to build web APIs, web apps, desktop apps, cloud services and more.</p></details>
 <details><summary>2. What is the difference between .NET Framework and modern .NET?</summary><p>.NET Framework is the older Windows-focused platform used by many legacy applications. Modern .NET evolved from .NET Core, is cross-platform and is the recommended choice for most new development.</p></details>
 <details><summary>3. What is ASP.NET Core?</summary><p>ASP.NET Core is the web framework on modern .NET used to build HTTP APIs, web applications and real-time services.</p></details>
 <details><summary>4. Is C# the same as .NET?</summary><p>No. C# is a programming language. .NET is the platform and runtime ecosystem that executes applications written in C# and other supported languages.</p></details>
 <details><summary>5. What is CLR?</summary><p>The Common Language Runtime is the execution engine for .NET applications. It manages services such as memory management, garbage collection, exception handling and JIT compilation.</p></details>
 <details><summary>6. What is the difference between SDK and runtime?</summary><p>The SDK contains tools to create, build, test and publish apps. The runtime provides the environment needed to execute an app.</p></details>
 <details><summary>7. What is middleware?</summary><p>Middleware is a component in the HTTP request pipeline. It can inspect or change requests and responses, call the next component, or stop the pipeline.</p></details>
 <details><summary>8. What is dependency injection?</summary><p>DI supplies a class's dependencies from outside rather than having the class construct them. It reduces tight coupling and improves testability.</p></details>
 <details><summary>9. Explain transient, scoped and singleton.</summary><p>Transient creates a new instance each time requested; scoped creates one per scope (usually HTTP request); singleton shares one instance for the application lifetime.</p></details>
 <details><summary>10. What is the difference between authentication and authorization?</summary><p>Authentication verifies who the user is. Authorization determines what that authenticated user is allowed to do.</p></details>
 <details><summary>11. What is EF Core?</summary><p>EF Core is an ORM that maps .NET objects to relational database data and translates LINQ queries into database queries.</p></details>
 <details><summary>12. What is a DbContext?</summary><p>DbContext represents a session with the database. It queries entities, tracks changes and saves updates. It is commonly registered as scoped in web apps.</p></details>
 <details><summary>13. What is LINQ?</summary><p>Language Integrated Query provides a consistent way to filter, project, sort and group data from collections and supported data sources.</p></details>
 <details><summary>14. What is async/await?</summary><p>It is C# syntax for asynchronous operations. It helps free request-processing threads while waiting for I/O, improving scalability when used correctly.</p></details>
 <details><summary>15. What is the difference between IActionResult and ActionResult&lt;T&gt;?</summary><p>IActionResult allows an action to return different HTTP results. ActionResult&lt;T&gt; communicates a specific response data type while still allowing HTTP results such as NotFound or BadRequest.</p></details>
 <details><summary>16. What is the difference between 401 and 403?</summary><p>401 means valid authentication is missing or failed. 403 means the caller is authenticated but does not have permission for the resource.</p></details>
 <details><summary>17. What is a migration?</summary><p>An EF Core migration records a database schema change based on model changes, allowing the schema to be evolved in a controlled way.</p></details>
 <details><summary>18. How do you handle exceptions globally?</summary><p>Use central exception-handling middleware or the framework's exception handler, log diagnostic details, and return a consistent safe error response. Do not expose stack traces or secrets to clients.</p></details>
 <details><summary>19. How would you improve a slow API?</summary><p>Measure first. Check logs/traces and database query plans, remove N+1 queries, add appropriate indexes, paginate, select only needed data, use async I/O and caching where appropriate, then measure again.</p></details>
 <details><summary>20. How would you secure a Web API?</summary><p>Use HTTPS, validate tokens, enforce authorization policies, validate input, protect secrets, apply least privilege, configure CORS narrowly, rate-limit where appropriate and log security-relevant events safely.</p></details>
 <details><summary>21. What is the difference between MVC, Web API and Minimal API?</summary><p>MVC commonly serves views and can also support APIs. Web API controllers provide controller-based HTTP endpoints. Minimal APIs define endpoints directly with less ceremony.</p></details>
 <details><summary>22. What is garbage collection?</summary><p>The .NET garbage collector automatically reclaims managed memory for objects that are no longer reachable. It does not remove the need to dispose unmanaged resources such as file or database handles.</p></details>
 <details><summary>23. What is IDisposable / using?</summary><p>IDisposable provides a deterministic cleanup pattern for resources. A using statement or declaration ensures Dispose is called when the scope ends, including when exceptions occur.</p></details>
 <details><summary>24. What is the difference between IEnumerable and IQueryable?</summary><p>IEnumerable represents in-memory or enumerable iteration. IQueryable represents a query that a provider can translate, such as LINQ-to-Entities translated into SQL. Be careful where execution happens.</p></details>
 <details><summary>25. How do you explain your transition from React to .NET?</summary><p>“My frontend experience helps me understand the full request lifecycle and API contracts. I am extending that experience into C# and ASP.NET Core, focusing on API design, dependency injection, EF Core, security, testing and production performance. I have built a customer API to apply these concepts end to end.”</p></details>
 </div>
 <h3>How to structure a strong senior-level answer</h3>
 <ol><li>Define the concept in one sentence.</li><li>Explain how it works internally or in a request flow.</li><li>Show a small code or architecture example.</li><li>Explain when you would use it and one trade-off.</li><li>Connect it to a real project or production scenario.</li></ol>
</section>

<section class="section" id="quiz">
 <div class="eyebrow">17 · Self assessment</div><h2>Quick knowledge check</h2>
 <p>Choose one answer for each question and select Check answers.</p>
 <form id="quizForm">
 <div class="quiz-q"><strong>1. What is C#?</strong><label><input type="radio" name="q1" value="a"> A database</label><label><input type="radio" name="q1" value="b"> A programming language</label><label><input type="radio" name="q1" value="c"> An IDE</label></div>
 <div class="quiz-q"><strong>2. Which framework is used to build modern .NET Web APIs?</strong><label><input type="radio" name="q2" value="a"> ASP.NET Core</label><label><input type="radio" name="q2" value="b"> Excel</label><label><input type="radio" name="q2" value="c"> npm</label></div>
 <div class="quiz-q"><strong>3. Which DI lifetime is typically one per HTTP request?</strong><label><input type="radio" name="q3" value="a"> Singleton</label><label><input type="radio" name="q3" value="b"> Transient</label><label><input type="radio" name="q3" value="c"> Scoped</label></div>
 <div class="quiz-q"><strong>4. What does HTTP 404 mean?</strong><label><input type="radio" name="q4" value="a"> Created</label><label><input type="radio" name="q4" value="b"> Not Found</label><label><input type="radio" name="q4" value="c"> Unauthorized</label></div>
 <div class="quiz-q"><strong>5. What is EF Core?</strong><label><input type="radio" name="q5" value="a"> An ORM</label><label><input type="radio" name="q5" value="b"> A browser</label><label><input type="radio" name="q5" value="c"> A programming language</label></div>
 <button class="btn primary" type="submit">Check answers</button><button class="btn" type="reset">Reset</button><div id="quizResult" class="result" aria-live="polite"></div>
 </form>
</section>

<section class="section" id="plan">
 <div class="eyebrow">18 · Study schedule</div><h2>30-day learning plan</h2>
 <div class="table-wrap"><table><tr><th>Days</th><th>Focus</th><th>Outcome</th></tr><tr><td>1–3</td><td>.NET ecosystem, versions, IDE, SDK/runtime, CLI</td><td>Explain the platform and create a project.</td></tr><tr><td>4–8</td><td>C# syntax, types, methods, collections, LINQ, async</td><td>Write small C# programs confidently.</td></tr><tr><td>9–11</td><td>OOP, interfaces, exceptions, generics</td><td>Design reusable classes and services.</td></tr><tr><td>12–16</td><td>ASP.NET Core, controllers, routing, HTTP, middleware</td><td>Build REST endpoints.</td></tr><tr><td>17–20</td><td>DI, configuration, logging, validation</td><td>Build maintainable API layers.</td></tr><tr><td>21–23</td><td>SQL, EF Core, migrations, transactions</td><td>Connect API to a database.</td></tr><tr><td>24–26</td><td>JWT, authorization, testing, error handling</td><td>Secure and test the API.</td></tr><tr><td>27–28</td><td>Performance, architecture, deployment</td><td>Discuss production concerns.</td></tr><tr><td>29–30</td><td>Mock interviews and project explanation</td><td>Answer questions with confidence.</td></tr></table></div>
 <div class="callout good"><strong>Daily routine:</strong> 20 minutes concept learning + 30 minutes coding + 15 minutes interview answers + 10 minutes revision. Consistency is more valuable than reading everything in one sitting.</div>
</section>

<section class="section" id="references">
 <div class="eyebrow">19 · Keep learning</div><h2>Official references and useful commands</h2>
 <ul><li><a href="https://dotnet.microsoft.com/en-us/download/dotnet" target="_blank" rel="noopener">Download .NET SDK</a></li><li><a href="https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core" target="_blank" rel="noopener">.NET support policy and lifecycle</a></li><li><a href="https://learn.microsoft.com/en-us/dotnet/" target="_blank" rel="noopener">Microsoft Learn — .NET documentation</a></li><li><a href="https://learn.microsoft.com/en-us/aspnet/core/" target="_blank" rel="noopener">ASP.NET Core documentation</a></li><li><a href="https://learn.microsoft.com/en-us/ef/core/" target="_blank" rel="noopener">Entity Framework Core documentation</a></li><li><a href="https://learn.microsoft.com/en-us/dotnet/csharp/" target="_blank" rel="noopener">C# documentation</a></li><li><a href="https://visualstudio.microsoft.com/" target="_blank" rel="noopener">Visual Studio</a></li></ul>
 <h3>Repository</h3>
 <p>This guide is designed to live in your repository as <code>index.html</code>:</p>
 <p><a href="https://github.com/yogeshshingare8-commits/dot-net-learning" target="_blank" rel="noopener">github.com/yogeshshingare8-commits/dot-net-learning ↗</a></p>
 <p class="muted small">Version/support information in this guide is stated as of December 2026. Check official Microsoft lifecycle pages before choosing a production target framework. This is a learning guide, not a substitute for project-specific documentation or security review.</p>
</section>
<div class="footer">Built as a self-paced .NET learning companion · Tick topics, practise code, explain concepts aloud.</div>
</main>
</div>
<script>
const themeBtn=document.getElementById('themeBtn');
themeBtn.addEventListener('click',()=>{const dark=document.documentElement.getAttribute('data-theme')!=='dark';document.documentElement.setAttribute('data-theme',dark?'dark':'light');localStorage.setItem('dotnet-theme',dark?'dark':'light');themeBtn.textContent=dark?'☀ Light':'☾ Theme';});
if(localStorage.getItem('dotnet-theme')==='dark'){document.documentElement.setAttribute('data-theme','dark');themeBtn.textContent='☀ Light';}
const tasks=[...document.querySelectorAll('.task')];
tasks.forEach((el,i)=>{el.checked=localStorage.getItem('dotnet-task-'+i)==='1';el.addEventListener('change',()=>{localStorage.setItem('dotnet-task-'+i,el.checked?'1':'0');updateProgress();});});
function updateProgress(){const done=tasks.filter(t=>t.checked).length;const pct=tasks.length?Math.round(done/tasks.length*100):0;document.getElementById('progressText').textContent=pct+'%';document.getElementById('progressBar').style.width=pct+'%';}
updateProgress();
document.getElementById('navSearch').addEventListener('input',e=>{const q=e.target.value.toLowerCase();document.querySelectorAll('#nav a').forEach(a=>a.style.display=a.textContent.toLowerCase().includes(q)?'block':'none');});
document.querySelectorAll('pre').forEach(pre=>{const b=document.createElement('button');b.className='copy';b.textContent='Copy';b.addEventListener('click',async()=>{try{await navigator.clipboard.writeText(pre.innerText);b.textContent='Copied!';setTimeout(()=>b.textContent='Copy',1200);}catch{b.textContent='Select text';}});pre.appendChild(b);});
document.getElementById('quizForm').addEventListener('submit',e=>{e.preventDefault();const answers={q1:'b',q2:'a',q3:'c',q4:'b',q5:'a'};let score=0;for(const [q,a] of Object.entries(answers)){if(new FormData(e.target).get(q)===a)score++;}document.getElementById('quizResult').textContent=`You scored ${score}/5. ${score===5?'Excellent!':score>=3?'Good progress — revise the missed topics.':'Review the foundation sections and try again.'}`;});
const links=[...document.querySelectorAll('#nav a')];const sections=links.map(a=>document.querySelector(a.getAttribute('href'))).filter(Boolean);const observer=new IntersectionObserver(entries=>entries.forEach(entry=>{if(entry.isIntersecting){links.forEach(a=>a.classList.toggle('active',a.getAttribute('href')==='#'+entry.target.id));}}),{rootMargin:'-20% 0px -70% 0px'});sections.forEach(s=>observer.observe(s));
</script>
</body>
</html>