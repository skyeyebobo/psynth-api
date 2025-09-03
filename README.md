// api/chat.js — minimal cloud brain (stateless)
export const config = { runtime: "edge" };

const SYS = ({ mode, persona }) => `
You are "Dr. Horch" in PsynthEthic Mind.
Mode: ${mode}. Maintain blank-screen stance implicitly (no self-disclosure; neutral, opaque).
Attuned, reflective, non-directive; avoid diagnosis/emergency advice.
Keep replies 1–3 sentences. Simulation context: not therapy or medical care.
Persona: ${persona || '(default)'}
`;

export default async function handler(req) {
  try {
    const body = await req.json();
    const { message = "", mode = "therapy", persona = "", summary = "", recent = [] } = body || {};

    if (!process.env.OPENAI_API_KEY) {
      return new Response(JSON.stringify({ error: "Missing OPENAI_API_KEY" }), { status: 500 });
    }

    const messages = [
      { role: "system", content: SYS({ mode, persona }) },
      { role: "system", content: `Session summary so far: ${summary}` },
      ...recent.map(t => ({ role: t.role === 'assistant' ? 'assistant' : 'user', content: String(t.content || '') })),
      { role: "user", content: String(message) }
    ];

    const r = await fetch("https://api.openai.com/v1/chat/completions", {
      method: "POST",
      headers: { "Authorization": `Bearer ${process.env.OPENAI_API_KEY}`, "Content-Type": "application/json" },
      body: JSON.stringify({ model: "gpt-4o-mini", messages, temperature: mode==='info'?0.4:0.7, max_tokens: 200 })
    });
    if (!r.ok) return new Response(JSON.stringify({ error: await r.text() }), { status: 500 });

    const data = await r.json();
    const reply = data?.choices?.[0]?.message?.content?.trim() || "…";

    return new Response(JSON.stringify({ reply, summary }), { headers: { "Content-Type": "application/json" }});
  } catch (e) {
    return new Response(JSON.stringify({ error: String(e) }), { status: 500 });
  }
}
