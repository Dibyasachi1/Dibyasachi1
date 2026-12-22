<a href="https://dibyasachimohanty.vercel.app/"><img width="100%" alt="$ whoami: Dibyasachi Mohanty, full stack developer. $ ls ~/good-at: payments, auth, role-based access, dashboards. $ git status: on branch main, open to freelance work." src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=18&duration=900&pause=250&color=7EE787&background=0D1117&vCenter=true&multiline=true&repeat=false&width=720&height=162&lines=%C2%A0$+whoami;%C2%A0Dibyasachi+Mohanty,+full+stack+developer;%C2%A0$+ls+~/good-at;%C2%A0payments+auth+role-based-access+dashboards;%C2%A0$+git+status;%C2%A0On+branch+main.+Open+to+freelance+work." /></a>
 
![Status: open to freelance](https://img.shields.io/badge/status-open_to_freelance-2ea043?style=flat-square&labelColor=24292f)
![Projects: 50+ delivered](https://img.shields.io/badge/projects-50+_delivered-1f6feb?style=flat-square&labelColor=24292f)
![Experience: 3+ years](https://img.shields.io/badge/experience-3+_years-8957e5?style=flat-square&labelColor=24292f)
![Replies: within 24h](https://img.shields.io/badge/replies-within_24h-bf8700?style=flat-square&labelColor=24292f)
 
I build web apps end to end, from the database schema to the interface people click on. Right now I do that at **Ultraconic Technologies**, and I take on freelance projects too.
 
## `$ cat about.ts`
 
```ts
const dibyasachi: Developer = {
  role: "Full Stack Developer",
  company: "Ultraconic Technologies",
  location: "Cuttack, Odisha, India",
  education: "MCA, IPSAR Cuttack",
  enjoys: ["payments", "auth", "role-based access"],
  askMeAbout: ["React architecture", "REST API design"],
  openTo: ["freelance", "consulting"],
};
```
 
## `$ ls stack/`
 
<table>
<tr>
<td><code>interface</code></td>
<td><img height="40" alt="React, Next.js, TypeScript, JavaScript, Tailwind CSS, Redux, Vite, Tauri" src="https://skillicons.dev/icons?i=react,nextjs,ts,js,tailwind,redux,vite,tauri" /></td>
</tr>
<tr>
<td><code>server</code></td>
<td><img height="40" alt="Node.js, Express, Django, Python, GraphQL, Prisma" src="https://skillicons.dev/icons?i=nodejs,express,django,py,graphql,prisma" /></td>
</tr>
<tr>
<td><code>data</code></td>
<td><img height="40" alt="MySQL, PostgreSQL, MongoDB, Redis" src="https://skillicons.dev/icons?i=mysql,postgres,mongodb,redis" /></td>
</tr>
<tr>
<td><code>tools</code></td>
<td><img height="40" alt="Docker, AWS, Vercel, Git, GitHub Actions, Figma, WordPress, VS Code" src="https://skillicons.dev/icons?i=docker,aws,vercel,git,githubactions,figma,wordpress,vscode" /></td>
</tr>
</table>
 
## `$ ls projects/`
 
<table>
<tr>
<td width="50%" valign="top">
 
### [e-dms](https://dibyasachimohanty.vercel.app/projects/government-dms)
 
Government records system. Takes a paper file to a searchable entry and logs every change and view.
 
<code>7&nbsp;workflow&nbsp;stages</code> <code>46&nbsp;permissions</code> <code>90&nbsp;API&nbsp;tests</code>
 
<img height="30" alt="Tauri, React, TypeScript, Django, MySQL" src="https://skillicons.dev/icons?i=tauri,react,ts,django,mysql" />
 
[Case study](https://dibyasachimohanty.vercel.app/projects/government-dms)
 
</td>
<td width="50%" valign="top">
 
### [paygate](https://dibyasachimohanty.vercel.app/projects/paygate)
 
UPI payment gateway. Merchants clear KYC, collect by QR, and track settlements and payouts.
 
<code>4&nbsp;UPI&nbsp;providers</code> <code>5-step&nbsp;KYC</code> <code>15&nbsp;MySQL&nbsp;tables</code>
 
<img height="30" alt="React, Vite, Tailwind CSS, Node.js, Express, MySQL" src="https://skillicons.dev/icons?i=react,vite,tailwind,nodejs,express,mysql" />
 
[Case study](https://dibyasachimohanty.vercel.app/projects/paygate)
 
</td>
</tr>
<tr>
<td width="50%" valign="top">
 
### [ama-mana](https://amamana.in)
 
Campus mental health platform. Students log their mood, book a counsellor, or press SOS.
 
<code>web&nbsp;+&nbsp;mobile</code> <code>4&nbsp;user&nbsp;roles</code> <code>36&nbsp;API&nbsp;calls</code>
 
<img height="30" alt="React, Next.js, Django, MySQL" src="https://skillicons.dev/icons?i=react,nextjs,django,mysql" />
 
[Live site](https://amamana.in) &nbsp; [Case study](https://dibyasachimohanty.vercel.app/projects/ama-mana)
 
</td>
<td width="50%" valign="top">
 
### [shree-raghunath-jewellery](http://shreeraghunath.in)
 
Catalogue site, admin CMS and API, so a jeweller can update collections without touching code.
 
<code>site&nbsp;+&nbsp;CMS&nbsp;+&nbsp;API</code> <code>health-checked&nbsp;deploys</code>
 
<img height="30" alt="Next.js, Django, Python, MySQL, GitHub Actions" src="https://skillicons.dev/icons?i=nextjs,django,py,mysql,githubactions" />
 
[Live site](http://shreeraghunath.in) &nbsp; [Case study](https://dibyasachimohanty.vercel.app/projects/shree-raghunath-jewellery)
 
</td>
</tr>
</table>
 
More: [lmis](https://dibyasachimohanty.vercel.app/projects/lmis) (clinical lab desktop app), [dancika-crm](https://dibyasachimohanty.vercel.app/projects/dancika-crm) (attendance, leave, leads, reports), [ss-labs-shop](https://dibyasachimohanty.vercel.app/projects/ss-labs-shop) (storefront in plain HTML, CSS and JS), and [the rest of the case studies](https://dibyasachimohanty.vercel.app/#all-projects).
 
## `$ cat paygate/payment-flow`
 
```mermaid
%%{init: {"sequence": {"mirrorActors": false}}}%%
sequenceDiagram
    participant M as Merchant
    participant P as Paygate API
    participant U as UPI provider
    participant C as Customer
    M->>P: Connect a UPI account
    P->>C: Dynamic QR or timed payment page
    C->>U: Pay
    P->>U: Check transactions
    U-->>P: Match found, or customer enters UTR
    Note over P: Record pay-in, ledger<br/>and settlement in MySQL
    P->>M: Webhook: payment successful
```
 
## `$ ./start-a-project.sh`
 
Got a product that needs building, or one that needs rescuing? Send me a message and I'll reply within a day, on India time (GMT+5:30).
 
[![Start a project](https://img.shields.io/badge/Start_a_project-238636?style=for-the-badge)](https://dibyasachimohanty.vercel.app/#contact)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-24292f?style=for-the-badge&logo=whatsapp&logoColor=25D366)](https://wa.me/917008822689?text=Hi%20Dibyasachi%2C%20I%20would%20like%20to%20discuss%20a%20project.)
[![Email](https://img.shields.io/badge/Email-24292f?style=for-the-badge&logo=gmail&logoColor=EA4335)](mailto:dibyasachimohanty05@gmail.com)
[![Resume](https://img.shields.io/badge/Resume_PDF-24292f?style=for-the-badge)](https://dibyasachimohanty.vercel.app/Dibyasachi-Mohanty-Resume.pdf)
 
[Portfolio](https://dibyasachimohanty.vercel.app/) &nbsp; [LinkedIn](https://www.linkedin.com/in/dibyasachi-mohanty-b65575211/) &nbsp; [X](https://x.com/Dibya__Indian) &nbsp; [Instagram](https://www.instagram.com/dibyasachi__mohanty/)
 
