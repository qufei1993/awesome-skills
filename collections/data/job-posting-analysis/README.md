# Job posting analysis

Compare advertised pay, employer hiring activity and changes in job postings using a supplied dataset.

## Overview

These skills separate different questions about the same postings. A salary comparison needs comparable pay periods. A hiring comparison needs distinct openings per employer. A trend needs two snapshots with matching filters and known collection dates.

## Scenarios

- Count how many distinct postings disclose pay before comparing ranges.
- Compare two employers in one city without counting each worksite as another opening.
- Check whether a rise in the share of SQL roles reflects fewer postings overall.

## Usage

Start with a dated export and identify the role, location and time window. Keep the analysis local unless you choose an external search. The [Jobs API](https://thejobsapi.com) offers a daily US sample without credentials. Account searches use a key and consume plan allowance. Avoid drawing trends from rotating samples.

## Skills

- [Salary research](https://github.com/thejobsapi/skills/tree/main/skills/salary-research)
- [Competitor hiring](https://github.com/thejobsapi/skills/tree/main/skills/competitor-hiring)
- [Job market trends](https://github.com/thejobsapi/skills/tree/main/skills/job-market-trends)

## Source

https://github.com/thejobsapi/skills
