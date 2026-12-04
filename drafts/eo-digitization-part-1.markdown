---
layout: post
title:  "Digitizing NYC Mayoral Executive Orders"
subtitle: ""
date: 2026-11-17 13:20:00
categories: blog
permalink: /drafts/eo-digitization-e4bde0/
noindex: true
---

<style>
code {
  white-space: pre-wrap;
}
img {
  max-width: 100%;
  height: auto;
}
</style>

<h3>DRAFT. To be published on BetaNYC's blog</h3>

Recently, BetaNYC compiled all of New York City's [mayoral executive orders](https://github.com/BetaNYC/nyc-executive-orders#nyc-executive-orders){:target="_blank"} from 1946 til the present. We were initially inspired by NYC Administrative Code § 3-113.1 (added by Local Laws 2020/078 and 2022/040, in effect since June 2023), which requires that the City publish, on a single webpage, "a true and complete compilation of all mayoral executive orders." [link](https://codelibrary.amlegal.com/codes/newyorkcity/latest/NYCadmin/0-0-0-244){:target="_blank"}.

I think you can argue that technically, this compilation exists. It's [here](https://a860-gpp.nyc.gov/catalog?agency=All&f%5Breport_type_sim%5D%5B%5D=Executive+Orders&locale=en&per_page=20&search_field=all_fields&sort=date_published_ssi+asc){:target="_blank"}. This site is published by the Department of Records (DORIS) -- it is essentially a filtered view of the Government Publications Portal (GPP). We can debate a couple of points, like whether PDF scans with either no OCR layer, or a relatively low-quality one, are "machine-readable" -- or, alternatively, whether this page of PDF links is "capable of being downloaded in bulk"... but, I'm not a lawyer and I am grateful this archive exists. 

Legal semantics aside, in practice, I would argue that this compilation could be significantly easier for researchers -- whether they be policy analysts in city government, researchers leveraging NLP methods, or members of the public with an AI agent and a bit of curiosity (cough, cough) -- to use. I've noticed three major reasons for this:

1. The challenges associated with pulling the PDFs in bulk from this site.
2. The lack of OCR'd text on many of the EOs.
3. The quality of the OCR'd text when it is there. 

That said, I do want to give props to DORIS for what was surely a herculean task to find these historical EOs, break them out order-by-order, and get them published on GPP (done in 2020 in response to this law, I imagine).

To give you a sense, here's one of the worst. In this case, the text was clearly generated from an upside-down scan.

![bad text](/static/images/bad-eo-scan.png)

Usually, the errors aren't so substantial, but are meaningful (eg incorrect dates, garbled text, etc.)

With this in mind, we initially wanted to do the following:
- Compile all mayoral EOs across all of New York City's history, ideally even before 1974 (the Local Law's requirement).
- Make the archive easily downloadable and usable, without having to scrape DORIS and GPP.
- Provide a consistent and high-quality text layer for every PDF.

Here's what we have done:
### Compile
- We have compiled every mayoral EO since 1946. Before that, EOs were published in the City Record, which will be a more involved process to both digitize those publications and then specifically extract the EOs from each edition.
- From 1946 - 1974, we separated out large, bundled compilation volumes into individual EOs.
- Basically, we scraped DORIS so you don't have to.

### Download, use, and explore
- We have put the archive up on github for bulk download and consumption: [https://github.com/BetaNYC/nyc-executive-orders#nyc-executive-orders](https://github.com/BetaNYC/nyc-executive-orders#nyc-executive-orders){:target="_blank"}
- Created web tool where you can search and view the EOs: [https://betanyc.github.io/nyc-eo-explorer/](https://betanyc.github.io/nyc-eo-explorer/){:target="_blank"}
  - This tool also includes initial analyses of city agencies, their names, and their relationships (more below)

### Consistent, quality text
- We used a high-quality, locally-running vision-language model (VLM) to provide digitally-native text for most PDFs (a few remain to be run). This can be found in the repo itself, or you can use the explorer to search and view the transcribed text.
- For fun we also extracted the city seals, mayoral signatures, and other various and sundry images in the pre-1974 EOs, which often had various attachments with funny graphics and other images. [https://betanyc.github.io/nyc-eo-explorer/#view=pictures](https://betanyc.github.io/nyc-eo-explorer/#view=pictures){:target="_blank"}

### Bonus content
We have begun to explore this dataset ourselves!
- First, we compiled every organizational entity named in an EO. This could be city agencies, mayoral offices, independent commissions, or anything else that gets named in EOs. We are using a heuristic but our goal is to capture every name and "nickname" (e.g. many people still refer to OTI as DOITT) that NYC government entities get referred to as.
- We also created graphs of agencies, their lineages, and their co-occurrences in EOs. This helps tell us what mayoral agencies are related, often work together, and piece together the history of agency formations and reorganizations
- After discovering a number of EOs relating to computing technology, we've begun to research the history of the city's use of digital computers in municipal operations. A fun follow-up post to this one will further explore this.
- We discovered that there is nothing new under the sun when it comes to consolidating building-related issues in New York City. These EOs are just the tip of the iceberg. "One-stop service" sounds a lot like the central permitting hub that New Yorkers just voted on...
    - [https://betanyc.github.io/nyc-eo-explorer/#view=entities&eo=1967-EO-054](https://betanyc.github.io/nyc-eo-explorer/#view=entities&eo=1967-EO-054){:target="_blank"}
    - [https://betanyc.github.io/nyc-eo-explorer/#view=entities&eo=1961-EO-088](https://betanyc.github.io/nyc-eo-explorer/#view=entities&eo=1961-EO-088){:target="_blank"}


To start, we wanted to put the resources we've created out there. We are going to make blog posts about:
1. Scraping these EOs from DORIS and digitizing them with modern, VLM-based OCR
2. The analyses we've done on agencies, their lineages, and their many names
3. The history of computing technology in NYC government

A fun preview of what's to come: Mayor John Lindsay, positively smoldering at the camera. This is from an executive memo he sent to his entire cabinet. About computers.
![john lindsay hunk](/static/images/lindsay_hunk.png)

Stay tuned for more.
