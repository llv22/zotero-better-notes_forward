# Better Notes Template: Academic Paper Reading Note

A structured note template for Zotero Better Notes that generates a comprehensive academic paper reading note with:

- **Header**: Title, authors, and year extracted from the Zotero item
- **Abstract**: Auto-populated from the item's abstract field
- **Research sections**: Placeholders for Research Question, Methodology, Key Findings, Contributions/Innovations, Limitations, and Personal Insights
- **Annotations**: Auto-extracted PDF annotations sorted by page, color-coded with emoji indicators, styled blockquotes with colored borders, and per-annotation tags
- **Metadata**: Tags, creation date, and Zotero link
- **References footer**: Links to the source discussion, Claude Code, and template docs

## Template

```
// @use-markdown
// @link https://github.com/windingwind/zotero-better-notes/discussions/1546
// @link https://claude.ai/claude-code
# <span style="color: rgb(39, 174, 96)">📖 ${(() => {
const title = topItem.getField('title') || '';
const authors = topItem.getCreators().map(v => v.lastName + (v.firstName ? ' ' + v.firstName : '')).join(',');
const date = topItem.getField('date');
const year = date ? (date.match(/\d{4}/) ? date.match(/\d{4}/)[0] : '') : '';
return `${title} ${authors} · (${year}) ·`;
})()}</span>

**Abstract:** ${topItem.getField('abstractNote')}

**<span style="color: rgb(231, 76, 60)">❓ Research Question</span>**
<span style="color: rgb(52, 73, 94)">&#x3C;Summarize the core problem and challenges addressed in this paper based on the introduction></span>

**<span style="color: rgb(41, 128, 185)">🔧 Methodology</span>**
<span style="color: rgb(52, 73, 94)">&#x3C;Describe the pipeline from input to output, including data, model architecture, loss functions, and training stages></span>

**<span style="color: rgb(39, 174, 96)">📌 Key Findings</span>**
<span style="color: rgb(52, 73, 94)">&#x3C;Extract the main conclusions from the results, discussion, or summary sections></span>

**<span style="color: rgb(243, 156, 18)">💡 Contributions / Innovations</span>**
<span style="color: rgb(52, 73, 94)">&#x3C;Identify the theoretical or methodological contributions compared with prior work></span>

**<span style="color: rgb(155, 89, 182)">⚠️ Limitations</span>**
<span style="color: rgb(52, 73, 94)">&#x3C;Discuss limitations such as computational cost, parameter scale, methodological constraints, or generalization issues></span>

**<span style="color: rgb(245, 158, 11)">✨ Personal Insights</span>**
<span style="color: rgb(52, 73, 94)">&#x3C;Record inspirations, connections to your own research, or ideas worth exploring further></span>

**<span style="color: rgb(52, 152, 219)">📝 Annotations</span>**

${{
const attachmentIDs = topItem.getAttachments();
const attachments = Zotero.Items.get(attachmentIDs).filter(a => a.isPDFAttachment());
let allAnnotations = [];
for (const att of attachments) {
  const annots = att.getAnnotations();
  allAnnotations.push(...annots);
}
if (allAnnotations.length === 0) {
  return '<p><em>No annotations yet.</em></p>';
}
allAnnotations.sort((a, b) => {
  const pa = parseInt(a.annotationPageLabel) || 0;
  const pb = parseInt(b.annotationPageLabel) || 0;
  if (pa !== pb) return pa - pb;
  try {
    const posA = JSON.parse(a.annotationPosition);
    const posB = JSON.parse(b.annotationPosition);
    const yA = posA.rects ? posA.rects[0][3] : 0;
    const yB = posB.rects ? posB.rects[0][3] : 0;
    return yB - yA;
  } catch(e) { return 0; }
});
const colorMap = {
  '#ffd400': '🟡',
  '#ff6666': '🔴',
  '#5fb236': '🟢',
  '#2ea8e5': '🔵',
  '#a28ae5': '🟣',
  '#e56eee': '🩷',
  '#f19837': '🟠',
  '#aaaaaa': '⚪',
};
let html = '';
for (const annot of allAnnotations) {
  const type = annot.annotationType;
  if (type === 'ink') continue;
  const color = (annot.annotationColor || '').toLowerCase();
  const emoji = colorMap[color] || '📌';
  const page = annot.annotationPageLabel || '?';
  const text = annot.annotationText || '';
  const comment = annot.annotationComment || '';
  const tags = annot.getTags().map(t => t.tag);
  let inner = '';
  if (type === 'highlight' || type === 'underline') {
    inner += `<p>${emoji} <strong>p.${page}</strong> | <span style="background-color: ${color}40">&ldquo;${text}&rdquo;</span></p>`;
    if (comment) inner += `<p><strong>Comment:</strong> ${comment}</p>`;
  } else if (type === 'note' || type === 'text') {
    inner += `<p>💬 <strong>p.${page}</strong> | ${comment || text}</p>`;
  } else if (type === 'image') {
    inner += `<p>🖼️ <strong>p.${page}</strong> | <em>[Image annotation]</em></p>`;
    if (comment) inner += `<p><strong>Comment:</strong> ${comment}</p>`;
  }
  if (tags.length > 0) {
    inner += `<p>🏷️ <em>${tags.join(', ')}</em></p>`;
  }
  html += `<blockquote style="border-left: 3px solid ${color || '#ccc'}; padding-left: 8px; margin: 6px 0;">${inner}</blockquote>`;
}
return html;
}}$

🏷️ **Tags:** ${topItem.getTags().map(tagObj => tagObj.tag).join(', ') || ''}

📅 **Created:** <span style="color: rgb(249, 202, 72)">${(() => {
const now = new Date();
const year = now.getFullYear();
const month = String(now.getMonth() + 1).padStart(2, '0');
const day = String(now.getDate()).padStart(2, '0');
return `${year}-${month}-${day}`;
})()}</span>

🔗 **Source:** **<a href="zotero://select/library/items/${topItem.key}" rel="noopener noreferrer nofollow">Open in Zotero</a>**

---

<p style="color: rgb(149, 165, 166); font-size: 0.85em;">🛠️ <strong>Template References:</strong> <a href="https://github.com/windingwind/zotero-better-notes/discussions/1546" rel="noopener noreferrer nofollow">Zotero Better Notes Discussion #1546</a> | <a href="https://claude.ai/claude-code" rel="noopener noreferrer nofollow">Claude Code</a> | <a href="https://github.com/windingwind/zotero-better-notes/blob/master/docs/about-note-template.md" rel="noopener noreferrer nofollow">Template Docs</a></p>
```

## Color Map for Annotations

| Color | Hex | Emoji | Suggested Meaning |
|-------|-----|-------|-------------------|
| Yellow | `#ffd400` | 🟡 | General highlight |
| Red | `#ff6666` | 🔴 | Important |
| Green | `#5fb236` | 🟢 | Agree / Support |
| Blue | `#2ea8e5` | 🔵 | Question |
| Purple | `#a28ae5` | 🟣 | Key Concept |
| Pink | `#e56eee` | 🩷 | Todo |
| Orange | `#f19837` | 🟠 | Disagree |
| Gray | `#aaaaaa` | ⚪ | Neutral note |
