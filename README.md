# Super U — live demo

The agentic webapp from **Super U**, published as a static landing page.

**▶ Live: https://wjlgatech.github.io/super-u-demo/**

It runs in **simulated mode** out of the box (no backend needed). To connect a real
Super U backend, append `?api=`:

```
https://wjlgatech.github.io/super-u-demo/?api=https://your-super-u-host
```

- **Mechanical features** (Self-Attention-by-hand worksheet, checker, discernment check)
  work standalone.
- **LLM features** (skillfy / apply / twin scoring) light up once `?api=` points at a
  running Super U backend.

> This repo mirrors only the self-contained frontend (`index.html`) for the public
> landing page. The application source lives in the private `super-u` repo.
