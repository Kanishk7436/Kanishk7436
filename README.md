### Hi, I'm Kanishk 👋

**AI engineer.** I learn how a team really runs its work, find the hours that go into repetitive steps, and hand those steps to AI agents the team can trust. Then I measure them. My focus is the part after the demo: tool use and structured outputs that hold up on real data, guardrails enforced in code, evals with programmatic ground truth, prompt-injection tests, and CI that keeps every claim honest.

**What I build**

- **LLM agents and tool use:** Claude agents that query live systems through tools, chain lookups, and return schema-validated answers instead of free text
- **Evaluation:** graders checked against perfect and degenerate answers before any paid run, prompt-injection cases, and per-case cost and latency
- **Applied ML:** models judged on held-out data against simple baselines, with the result reported even when the simpler model wins
- **Data automation:** messy exports in, validated outputs out, with tests proving the validator catches bad data

**Featured work**

| Project | What it shows |
|---|---|
| [**AR Collections Agent**](https://github.com/Kanishk7436/ar-collections-agent) | A public rebuild of the **accounts-receivable agent I built at Power Brands**: it drafts payment reminders, reads customer replies, logs promises and disputes, and updates Monday.com, with a person approving every email. Claude tool use, policy enforced in code, injection-safe tools, and a 32-case eval against a rules baseline |
| [**AI Deal Finder**](https://github.com/Kanishk7436/ai-deal-finder) | A full-stack app (FastAPI + React) with a **tool-using Claude analyst**: three read-only tools, structured output, grounding rules, and a 26-case eval with deterministic graders and prompt-injection tests |
| [**AI Likely Seller**](https://github.com/Kanishk7436/ai-likely-seller) | A propensity model (XGBoost + Streamlit) measured on held-out data against a rule-of-thumb baseline, with a cross-validated comparison where logistic regression wins |
| [**Rent Roll Cleaner**](https://github.com/Kanishk7436/rentroll-cleaner) | A data pipeline that turns multi-row exports into clean workbooks, plus a validator whose own tests prove it catches corrupted output |
| [**RentCast Comp Intelligence**](https://github.com/Kanishk7436/rentcast-comps) | A Flask console over a third-party API, with a keyless demo mode so anyone can try it |

**Stack:** Python · Claude API (agents, tool use, structured outputs) · LLM evals · workflow automation (QuickBooks, PandaDoc, Monday.com) · FastAPI · Flask · Streamlit · React · pandas · scikit-learn · XGBoost · SQLAlchemy · pytest · GitHub Actions

**Open to AI Engineer roles.** [LinkedIn](https://linkedin.com/in/kanishkgohil) · [GitHub](https://github.com/Kanishk7436)
