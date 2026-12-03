---
layout: post
title: "SpectrSeqTools published in Analytical Chemistry"
date: 2026-09-25
type: paper
inline: false
summary: >-
  Our paper on SpectrSeqTools, an open-source package for reading the chemical modifications on RNA, is now published in _Analytical Chemistry_. From mass spectrometry data alone, it reconstructs both an RNA's sequence and its modifications without a reference, reads out up to 144 RNA modifications, and runs on a desktop computer. I co-led the analytics and the software development. [Paper](https://doi.org/10.1021/acs.analchem.6c02546) · [Code](https://github.com/spectrseq/spectrseqtools)
related_posts: false
---

Our paper on SpectrSeqTools and the associated package is now published in _Analytical Chemistry_.

DNA is often called the blueprint of the cell, and RNA its working copy. But RNA is not a plain copy: cells decorate it with small chemical marks, of which more than 170 kinds are known. These modifications shape how RNA folds, how long it survives, and how it is used to build proteins.

Yet we still cannot read most of them. Standard sequencing converts RNA into DNA, losing the modifications in the process, and other methods detect only a few types or need the sequence in advance. Until now, no automated method could read an unknown RNA together with its full range of modifications.

This matters because many modifications are needed for RNA to fold into its working shape. Transfer RNAs, the adaptors that translate the genetic code into proteins, depend on them in particular: sometimes a single methyl group is enough for correct folding, and poorly modified transfer RNAs are broken down by the cell. When the enzymes that place these marks fail, disease can follow. Defects in roughly half of the known modifying enzymes are linked to human conditions, now called modopathies, affecting the brain, kidneys, mitochondria, and many cancers.

SpectrSeqTools addresses part of this gap. Using mass spectrometry, which weighs molecules and their fragments, it reconstructs both the RNA sequence and its modifications from those weights alone, without a reference, and can read out up to 144 RNA modifications. The package is open source and runs easily on a desktop computer.

The work connects to the Human RNome Project, an international effort to map every human RNA and its modifications, often compared in ambition to the Human Genome Project.

I co-led the analytics and the software development on this project. My thanks to Shanice, Laura, Juan Magalang, and to Johannes Köster and Sidney Becker, as the senior authors.

- **Paper:** [doi.org/10.1021/acs.analchem.6c02546](https://doi.org/10.1021/acs.analchem.6c02546)
- **Code:** [github.com/spectrseq/spectrseqtools](https://github.com/spectrseq/spectrseqtools)
