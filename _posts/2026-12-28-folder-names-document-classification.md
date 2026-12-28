---
layout: post
title: "How Much Does the Folder Tell You About a Document?"
date: 2026-12-28 09:00:00+0900
description: I classify my work documents with local models, and wondered how much the folder and file name already say. On 1,018 hand-labeled files I compared content only, path only, both, and an embedding model fine-tuned on my own documents.
tags: knowledge-base local-LLM document-classification embedding fine-tuning
thumbnail: assets/img/folder-signal-thumb.png
og_image: /assets/img/folder-signal-thumb.png
giscus_comments: true
related_posts: false
published: true
toc:
  sidebar: left
---

<p class="text-center"><small><em>한국어 버전: <a href="{{ '/blog/ko/folder-names-document-classification/' | relative_url }}">문서 분류에서 폴더 정보는 얼마나 유효할까?</a></em></small></p>

{% include figure.liquid loading="eager" path="assets/img/folder-signal-hero.png" class="img-fluid rounded z-depth-1" alt="A sheet of paper passes one lens that reads its content and another that reads the tab of the folder it came from, before it drops into a row of sorting trays." %}

Work produces documents, and how well you can find them again decides a good part of how well you work. I have been through the usual tools: Finder, file managers such as Total Commander, a database like DEVONthink, a Markdown wiki like Obsidian. Lately I have been trying to get AI assistants to tell me what my files contain and where they are.

Two things get in the way. The first is cost. Our documents are full of figures and tables, so they are large, and a model that has to read images as well as text burns tokens quickly. The second matters more to me: the documents would leave the building. Experiment designs, methods, results and ideas for the next project are exactly what I do not want to upload to an outside service.

So, like many people, I ended up running local models over my files. Nothing unusual there. This is the same line of work as the [knowledge base I rebuilt three times]({{ '/blog/2026/knowledge-base-three-failures/' | relative_url }}); the current version is called filegraph.

## Isn't the folder information too?

While building it, one question kept coming back. My files are not scattered at random. I have filed them for years by my own rules, made so that I can find things: ideas go to an ideas folder as slides, experiment plans go to an experiment folder as word-processor files, results go back to the same folder as spreadsheets.

If so, the folder and the file name should say something about a document before anyone opens it. How much? I ran a small experiment with four questions. How well can a classifier name the type of a document from its content alone? From its folder and file name alone? From both? And what changes when the embedding model is fine-tuned on my own documents?

## Let's put the folders and file names to use

The data is my own work archive. From 6,845 parsed documents I drew 1,148 (a stratified random draw, so that rare types are present) and labeled every one myself. After dropping files that are not really documents, such as code and empty files, 1,018 remained for scoring, in 18 types: R&D plans, requests for proposals, call announcements, design notes, papers, project reports, trip reports and so on.

{% include figure.liquid loading="lazy" path="assets/img/folder-signal-flow-en.png" class="img-fluid rounded z-depth-1" alt="Diagram of the classification flow: file content and the folder plus file name are each turned into a vector by an embedding model, one of content, path or both is chosen, and a logistic regression names the document type. Below it, the evaluation: 1,018 hand-labeled files split into five groups by folder." caption="Classification flow and evaluation. Only the content-side embedding model is fine-tuned; the path side stays as it is." %}

The classifier is deliberately simple.

- **Content**: the first 8,000 characters of the text, turned into one vector by an embedding model ([Qwen3-Embedding-0.6B](https://arxiv.org/abs/2506.05176))
- **Folder and file name**: the path string, "top folder / subfolders / file name", turned into one vector by the same model
- **Decision**: a logistic regression on the chosen vectors (content, path, or the two joined)
- **Title, outline, purpose**: the title line, the lines that look like headings, and the purpose or overview section, pulled from the text and added the same way

For scoring I split the files into five groups by folder, trained on four and tested on the fifth, five times. Files from one folder never sit on both sides (574 folders), and copies or near copies of a test file are removed from training. Guessing a file from its neighbours in the same folder is not what I wanted to measure.

Fine-tuning means a [LoRA](https://arxiv.org/abs/2106.09685) adapter on the embedding model, trained on my type labels. Only the content vector changes; the path vector stays as it is. One model takes about 65 minutes to train on a Jetson AGX Thor, and the adapter is about 18 MB. Embedding, training and scoring all ran on my own machines.

## First result: the folder and file name say more than the text

{% include figure.liquid loading="lazy" path="assets/img/folder-signal-accuracy-en.png" class="img-fluid rounded z-depth-1" alt="Bar chart of accuracy. Content only: 58.8% with the embedding as is, 72.3% after fine-tuning. Folder and file name only: 68.2%. Both: 76.8% and 77.3%." caption="Accuracy on the same 1,018 files. With the embedding model as is, the folder and file name alone do better than the text alone." %}

| What the classifier looks at                           | Embedding as is | After fine-tuning |
| ------------------------------------------------------ | --------------: | ----------------: |
| Content only (start of the text)                       |           58.8% |             72.3% |
| Content + title, outline, purpose                      |           69.9% |             74.2% |
| Folder + file name only                                |           68.2% |                 - |
| Content + file name (no folders)                       |           67.0% |             73.7% |
| Content + folder + file name                           |           76.8% |             77.3% |
| Everything (content, title/outline/purpose, full path) |           76.5% |             77.7% |

Start with the embedding model used as is. The text alone gives 58.8%. The folder and file name alone give 68.2%: knowing where a file sits and what it is called was worth more than reading it. Together they reach 76.8%, which is 18.0 points above the text alone (95% interval 15.0 to 21.0). So the first answer is yes, the folder is information, and a lot of it.

For reference, a local LLM (gemma4:26b) given the same documents and a written definition of each type, text only, was right on 59.0%. That was measured before I tidied the type list, so it does not sit in the table above, but it suggests that text-only methods end up at a similar level.

## After training: with a better embedding model, the text says more

After fine-tuning on my documents, the text alone reaches 72.3%, a gain of 13.5 points (10.7 to 16.2). Add the folder and file name and it is 77.3%. The path is now worth 5.0 points (3.3 to 6.7) instead of 18.0.

It reads the same the other way round. For a classifier that already sees the path, fine-tuning adds 0.5 points (-1.7 to +2.8), which is no difference. I also tried a contrastive loss and full fine-tuning of a BERT-family model; the results were about the same.

This was a little disappointing: the two do not add up. Either one lifts the classifier well above the text alone, and both together stop near 77%. The title, outline and purpose features behave the same way. Without the path they add 11.1 points (8.6 to 13.7); with the path they add nothing (-0.3).

My reading is that fine-tuning learns from the text much of what the path was already saying. My folder and file names contain words like "RFP", "form" and "research note", and a tuned model learns to make the same distinctions from the body. Being told the same thing twice does not help.

## When the folder cannot be trusted

What happens to a classifier that leans on the folder when the folder is wrong? I gave a share of the test files the path of a file from an unrelated folder.

{% include figure.liquid loading="lazy" path="assets/img/folder-signal-wrong-path-en.png" class="img-fluid rounded z-depth-1" alt="Line chart. As the share of files with a wrong path grows from 0% to 100%, accuracy with the embedding as is falls from 76.8% to 27.3%, while the fine-tuned classifier declines gently from 77.3% to 67.8%." caption="Accuracy as more files carry the path of an unrelated folder. Dashed lines are classifiers that ignore the path." %}

| Share of files given a wrong path | 0%    | 10%   | 25%   | 50%   | 100%  |
| --------------------------------- | ----- | ----- | ----- | ----- | ----- |
| Content + path, embedding as is   | 76.8% | 71.8% | 64.4% | 51.9% | 27.3% |
| Content + path, after fine-tuning | 77.3% | 76.3% | 74.7% | 72.5% | 67.8% |

With the embedding as is, one wrong path in ten costs 5 points, and at one in two the classifier is at 51.9%, below what the text alone gives (58.8%). Past that point, looking at the folder hurts. The fine-tuned classifier declines far more gently.

How wrong are my real folders? I counted the files where a path-only classifier is confident and names a different type from my label: about 4% (estimated over the paths of roughly 11,000 files). On 37 such labeled files, the classifier with the embedding as is was right on 10.8% and the fine-tuned one on 35.1%. On the 227 files whose path clearly agrees with the type, it was 100.0% against 93.8%. The tuned model listens less to the folder, and pays a little for that when the folder is right.

Weighted by how my archive is actually filed, the gain from fine-tuning is -0.4 points (-2.5 to +1.8). None. So for now I have settled on the simpler option: the embedding as is, with content and path together.

## After thinking about it for a bit

Why did the path beat the text at first? My guess is that a general embedding model does not know my templates and vocabulary. While it cannot read the type off the text, a folder or file name that literally says "experiment" or "minutes" is the easier clue. Once the model is trained on my documents it reads the same information from the text, so the text alone passes the path alone and the path has less left to add. That is probably also why the two gains do not add up: both were reading the same information from two places.

One detail was instructive. I went back to a fresh sample of 239 files and marked whether each one was in the right place. I marked 1 as misplaced and 236 as fine. All 20 files that the classifier saw as "folder points to another type" were, to my eyes, exactly where they belong.

The files were not misfiled. The same type of document simply lives in folders of different character. An experiment design may sit in an experiment folder, in a technical documents folder, or in an ideas folder. I build folders around the work a document is needed for, and not around what type of document it is. A folder describes the context a document is used in, and it helps classification only as far as context and type overlap.

In short:

- **Folder and file name** are a strong signal. With a general embedding model used as is, they beat the text, and adding them is worth 18 points
- **After fine-tuning** on your own documents, the path is worth 5 points, and both together stop near 77%
- **Leaning on the folder is fragile**. Files under the wrong folder are mostly misclassified, and at one in two the path does more harm than good
- **Which to choose** depends on the archive. If it is well filed, the path gives you most of the gain with no training. If it is an inbox of received files, fine-tuning looks like the safer choice

The limits are plain. This is one person's archive, labeled by one person. When I re-checked 325 of my labels, 12.0% changed. Naming habits repeat across my folders, so the path effect is probably flattering here; for someone else's archive, the text-only numbers are the safer expectation. And 77% is not a level I would trust without a check, so the plan is to compare unsure cases with an LLM's answer or send them to me.

How much do your folders say about your documents? If you are working on document classification, I hope these numbers are of some use.

2026 is almost over. I hope it was a good year for you.

## References

1. Zhang et al., [Qwen3 Embedding: Advancing Text Embedding and Reranking Through Foundation Models](https://arxiv.org/abs/2506.05176), arXiv:2506.05176, 2025
2. Hu et al., [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685), arXiv:2106.09685, 2021
