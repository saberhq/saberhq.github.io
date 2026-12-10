---
title: About
outputs: [html, markdown]
description: "I'm Saber Hafezqorani, a research scientist in AI for biology, interested in agentic scientific research and single-cell perturbation modeling."
layout: about
# Body headings render plain: no "Back to top" link (see layouts/_default/_markup/render-heading.html)
bookHeadingAnchor: false
# The words at the top of the page, top to bottom. Edit freely.
# kicker: the small mono line (shown in capitals). heading: the big pixel line; a full stop at
# the end is drawn in vermillion, a closing ":)" in carmine. lede: the sentence under it.
kicker: "About · Saber Hafezqorani"
heading: "Hi, my name’s Saber :)"
lede: "I’m interested in agentic scientific research, with a focus on AI for biology. Off work, you’ll find me snowboarding or digging into new music."
# The label over the text below (the home page carries the short version)
longLabel: "The long version"
aliases: ["/resume/"]
# The photo: a square picture in this folder, at least 448px wide, shown as a circle
photo: profile.jpg
photoAlt: "Saber Hafezqorani with a warm smile, in a cream fleece jacket, outdoors in front of a purple-grey painted wall."
# The page's picture in the about-me data (link previews show the share card)
images:
  - profile.jpg
# The topic tags close the long version. To add more sections later, put a <!--more--> line
# after the text below, then one "## heading" per section: each gets its own ruled block.
topics:
  - Perturb-seq
  - representation learning
  - long-read RNA-seq
topicAccent: Virtual Cell Challenge
---

My most recent project was [Sidechain](/sidechain/), my one-person entry to Arc Institute’s Virtual Cell Challenge 2026, which asks how a cell’s gene expression shifts when one gene is silenced, in cell lines where nobody has run that experiment. I ran it like a small research group with me as the only human, setting the research directions, the compute budget and every upload, while Claude Code agents read the papers, wrote the code and ran the experiments.

I started from an idea out of my first paper (Nucleic Acids Research, 2016), that the post-transcriptional regulation written in a transcript’s sequence would carry over from one cell line to the next, but a much simpler model beat it in my tests, and the entry I sent in the end borrows each knockdown’s effect from nine public CRISPRi screens. Sidechain finished 44th of 807 teams, and I was glad to see it hold up on the final round’s new cell lines, where I had to choose the entry from my own held-out tests with no leaderboard to look at. The way of working I built along the way is now an open-source kit, [`human-in-the-way`](https://github.com/saberhq/human-in-the-way), for anyone who runs many AI coding sessions on one project and still wants to be the one who decides.

Before Sidechain, I spent a year at Genentech (gRED), where I co-led end-to-end analysis of two genome-wide Perturb-seq screens of millions of cells. Working on them showed me how much each choice in the analysis, from quality-control thresholds to confounder correction and the statistical model, changes the biology you end up reading from the data. So I built mapdash, a set of interactive dashboards that put the results of different settings side by side, along with a sweep orchestrator that runs those settings as Nextflow pipelines on the cluster, and the team adopted both for benchmarking methods.

I earned my Ph.D. in Bioinformatics at the University of British Columbia (UBC), where I was advised by [Prof. Dr. Inanc Birol](https://www.bcgsc.ca/people/inanc-birol), working at the [Bioinformatics Technology Lab](https://www.birollab.ca/). During my Ph.D., I broadly worked on developing computational tools and software solutions for next-generation long-read sequencing technologies. My doctoral dissertation (see [here](https://open.library.ubc.ca/soa/cIRcle/collections/ubctheses/24/items/1.0444844)) was focused on utilizing machine learning in transcriptome analysis, and my time at the BC Cancer Genome Sciences Centre produced [`ntEmbd`](https://github.com/BirolLab/ntEmbd), a deep learning embedding model for nucleotide sequences, and [`NanoSim`](https://github.com/BirolLab/NanoSim), a long-read simulation suite the field uses for benchmarking (64,000+ downloads). Before starting at UBC, I received my M.Sc. in Bioinformatics from [METU](https://ii.metu.edu.tr/), where I was advised by Dr. Hilal Kazan and Dr. Yesim Aydin Son. My B.Sc. was in Information Technology Engineering.

This personal website is my notebook in public, where I share my journey in personal life and professional career. Say hi and stay in touch :)
