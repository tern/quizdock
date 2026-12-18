# Sample quizzes

本分支將 QuizDock 的 16 套內建範例改編為臺灣繁體中文（zh-TW）。填答題接受繁中及原文答案，媒體授權和署名沿用原始資料。

One folder per sample, in the bundle format ([docs/quiz-bundle.md](../../../docs/quiz-bundle.md)):
`quiz.json` next to its `media/`. The folder's name identifies the sample from one release to
the next: the catalogue replaces a sample in place when its `quiz.revision` goes up.

The media come from Wikimedia Commons, in the public domain or under CC BY (no SA, NC or ND,
so they fit a CC BY 4.0 quiz). `sources.json` lists where each came from; to fetch or change
them, edit it and run, from the repository root (Docker only):

```sh
tools/sample-media/run.sh [<folder>] [--force]
```

It writes the files under `media/` and each file's name, alt text, credit (and a sound's
waveform and loudness) into the `media` map of `quiz.json`.
`apps/backend/src/quizzes/samples/samples.spec.ts` checks every sample: a bundle the importer
takes, ready to play and to pass *Export for publication*; every question type; every slide
laid out by a layout; one aid at most per question; every media credited and used.

At each release, `tools/publish-samples/run.sh` writes them into the store collection
(`quizdock/quizdock-store-samples`), each with a preview picture for the store's cards.
