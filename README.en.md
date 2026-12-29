# Amazon A+ and gallery archiver

**[V · Verp Skills](https://github.com/Verp-1222/v-amazon-aplus-image-downloader)**  
Created by Verp · *Turn Experience into Intelligence.*

[中文](README.md) · [English](README.en.md)

Amazon A+ and gallery archiver — Validate ASINs in input order and flag duplicates; record authorized gallery and A+ URLs separately by module and position; package the manifest, reconcile failed downloads and deliver indexed galleries, analysis sheets and a design teardown

## Audience

For creative researchers. A poor fit if you cannot provide the inputs for step one.

## Problem and deliverables

record authorized gallery and A+ URLs separately by module and position → package the manifest, reconcile failed downloads and deliver indexed galleries, analysis sheets and a design teardown

## Preview

![Illustrative example](preview.png)

Illustrative example · Fictional scenario. Original preview in Chinese.

## Installation

Download and extract the repository ZIP. Copy the entire [en/amazon-aplus-image-downloader-en](./en/amazon-aplus-image-downloader-en/SKILL.md) folder to ~/.agents/skills/ and restart Codex.

Requires a SKILL.md-compatible agent.  Python 3.10+ · From the installed folder run `python -m pip install -r requirements.txt`. Live research requires authorized browser access. Workbook delivery requires XLSX editing.

## Try it

> $amazon-aplus-image-downloader-en Demonstrate the relevant step offline with this fictional input. A has six gallery and four A+ images. B has five gallery images only

Expected takeaway · 15 assets. No A+ found for B

## Workflow

1. Validate ASINs in input order and flag duplicates
2. record authorized gallery and A+ URLs separately by module and position
3. package the manifest, reconcile failed downloads and deliver indexed galleries, analysis sheets and a design teardown

## Files

`agents/` · `example.md` · `LICENSE.md` · `references/` · `requirements.txt` · `scripts/` · `SKILL.md` · `workflow.md`

## Limitations

Use authorized inputs only. Verify outputs and keep credentials and personal data private.

## Author and license

[Verp](https://github.com/Verp-1222) · [LICENSE](LICENSE.md) · Free personal use. Team deployment and redistribution require permission.
