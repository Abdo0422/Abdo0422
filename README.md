<p align="center">
  <img src="./header.svg" width="100%" alt="Terminal animation: from an empty folder to something people can use">
</p>

<h1 align="center">Hi, I'm Abderrahmane 👋</h1>
<p align="center">Full-stack developer · Casablanca · about 2 years of experience</p>
<p align="center"><i>This README is a project folder. Click a file to open or close it.</i></p>

---

<details open>
<summary>📄 <b>about.en.md</b> · 🇬🇧 English</summary>

I like taking a project from an empty folder to something people can use.

</details>

<details>
<summary>📄 <b>about.fr.md</b> · 🇫🇷 Français</summary>

Développeur full-stack basé à Casablanca, avec environ 2 ans d'expérience.
J'aime mener un projet depuis un dossier vide jusqu'à un produit utilisable.

**Projets choisis**

- **Aura** : agent IA de gestion de la présence sur les réseaux sociaux
- **MiniFlow** : gestionnaire de tâches hors ligne en Flutter
- **MicroFrontend** : application de location de voitures en micro-frontends

Ouvert aux missions freelance et aux collaborations. N'hésitez pas à me poser vos questions.

</details>

<details>
<summary>📄 <b>about.ar.md</b> · 🇲🇦 العربية</summary>
<div dir="rtl">

مطوّر Full-Stack مقيم في الدار البيضاء، بخبرة تقارب سنتين.
أحب أن أبني المشروع من الصفر حتى يصبح جاهزاً للاستعمال.

**مشاريع مختارة**

- **Aura**: وكيل ذكاء اصطناعي لإدارة الحضور على وسائل التواصل الاجتماعي
- **MiniFlow**: تطبيق لإدارة المهام يعمل دون اتصال، مبني بـ Flutter
- **MicroFrontend**: تطبيق لكراء السيارات بهندسة الواجهات المصغّرة

منفتح على العمل الحر والتعاون. مرحباً بأسئلتكم.

</div>
</details>

<details open>
<summary>📁 <b>projects/</b></summary>

| Project | What it is | Focus |
|:--|:--|:--|
| 🤖 [**Aura**](https://github.com/Abdo0422/Aura) | AI agent for managing social presence | AI agents |
| ✅ [**MiniFlow**](https://github.com/Abdo0422/MiniFlow) | Offline-first task manager in Flutter | Offline-first mobile |
| 🚗 [**MicroFrontend**](https://github.com/Abdo0422/MicroFrontend) | Car rental app split into microfrontends | Frontend architecture |

</details>

<details open>
<summary>🧰 <b>stack.json</b></summary>

```json
{
  "language": ["TypeScript"],
  "frontend": ["React", "Angular"],
  "backend":  ["Node.js / Express", "Laravel"],
  "mobile":   ["Flutter"]
}
```

</details>

<details>
<summary>🐛 <b>bug.js</b> · can you solve it?</summary>

A car rental wants to display its cheapest daily price:

```js
const prices = [1000, 250, 90];
console.log(prices.sort()[0]);
```

**What gets printed?**

<details>
<summary><kbd>A</kbd> 90</summary>
❌ That's what the customer expects, not what JavaScript does.
</details>

<details>
<summary><kbd>B</kbd> 250</summary>
❌ Not quite. How does <code>.sort()</code> compare values by default?
</details>

<details>
<summary><kbd>C</kbd> 1000</summary>
✅ Correct! By default, <code>.sort()</code> compares values as strings, so "1000" comes before "90".<br>
Fix: <code>Math.min(...prices)</code>
</details>

</details>

🗺️ **location.geojson** · go on, drag the map

```geojson
{
  "type": "Feature",
  "properties": { "name": "Abderrahmane, Casablanca" },
  "geometry": { "type": "Point", "coordinates": [-7.5898, 33.5731] }
}
```

<details open>
<summary>📬 <b>contact.sh</b></summary>

Open to freelance work and collaborations. Questions are welcome.

<a href="mailto:your@email.com"><kbd>&nbsp;📫 Email me&nbsp;</kbd></a>
<a href="your-link"><kbd>&nbsp;💼 LinkedIn&nbsp;</kbd></a>
<a href="https://github.com/Abdo0422/Abdo0422/issues/new?title=%F0%9F%91%8B+Hello&body=Say+hi+or+share+your+bug.js+answer"><kbd>&nbsp;✍️ Sign my guestbook&nbsp;</kbd></a>

</details>

<p align="center"><code>$ exit</code> · thanks for exploring</p>
