CS student at UT Arlington (2028). I write systems software, and the tests that prove whether it works.

- **[keel](https://github.com/Diyanshu009/keel)** · C. A storage engine (B+tree, buffer pool, write-ahead log) tested by cutting the power at random writes, 400 crash runs per build. Aiming crashes at checkpoints raised detection of a planted ordering bug from 7 to 24 of 400 runs.
- **[wake](https://github.com/Diyanshu009/wake)** · Python. Static test selection: given a change, which tests can it break? On networkx's 10,117 tests it selects 27% of the suite and catches every affected test for 92% of functions.
- **[wake-service](https://github.com/Diyanshu009/wake-service)** · Python, Docker, Google Cloud Run. A REST API around wake with a per-commit analysis cache, deployed on Cloud Run. On a real networkx fix the live service selected 4 of 9,248 tests; cached requests take 1.4 s instead of 39 s.
- **[turbofan-rul](https://github.com/Diyanshu009/turbofan-rul)** · Python. Remaining-life prediction on NASA's jet-engine data: test RMSE 12.87 cycles vs 43.07 for the baseline, with engine-grouped validation.

**Now (since Apr 2026):** independent research on making AI-written fixes trustworthy when the failing data can't be shared (private for now).

Looking for **Summer 2027** internships in systems, infrastructure, backend or developer tools · [LinkedIn](https://www.linkedin.com/in/diyanshu-goli) · [orangecountyhyd.in](https://orangecountyhyd.in), a site I built as an intern and still maintain
