---
license: cc-by-4.0
language:
- en
pretty_name: Survey Question Bank by Usertick
size_categories:
- 1K<n<10K
tags:
- survey
- questionnaire
- customer-feedback
- user-research
- nps
- csat
configs:
- config_name: default
  data_files: questions.csv
---
# Survey Question Bank by Usertick

4,740 survey questions in 359 topics across 15 sectors, from the question bank at [usertick.com/en/survey-questions](https://usertick.com/en/survey-questions). Each row is one question with its answer type, its scale or choices, and the page it comes from.

Usertick is a survey and feedback platform. On usertick.com, each topic's page also explains when to ask each question and what its answers tell you.

## Files

* `questions.csv`: one row per question. Lists (choices, matrix rows and columns, pairs) are JSON, and an empty cell means the question has no such setting.
* `questions.jsonl`: the same rows as JSON lines.

## Fields

| Field | What it holds |
| --- | --- |
| `id` | The topic and the question's place in it, such as `satisfaction-01` |
| `topic_slug`, `topic` | The topic's page address and its name |
| `sector` | The sector the topic belongs to |
| `question` | The question as it is asked |
| `type` | The answer type (see below) |
| `scale` | The top of a rating or effort scale |
| `min`, `max` | The ends of a numbered scale, slider or number |
| `multiple` | Whether several choices can be picked |
| `options` | The choices, in order |
| `rows`, `columns` | A matrix's rows and the columns each row is rated on |
| `pairs` | The pairs of a this or that question |
| `source_url` | The question's page on usertick.com |

## Answer types

| Type | Questions | The person answering |
| --- | --- | --- |
| `multiple_choice` | 827 | Picks a choice (several when `multiple` is true) |
| `text` | 648 | Writes an answer |
| `boolean` | 629 | Answers yes or no |
| `rating` | 357 | Gives a rating out of `scale` |
| `big_scale` | 336 | Picks a number from `min` to `max` |
| `dropdown` | 306 | Picks from a list (several when `multiple` is true) |
| `ces` | 240 | Rates how easy something was, 1 to `scale` |
| `ruler` | 236 | Marks a point from `min` to `max` |
| `matrix` | 215 | Rates each of `rows` on the same `columns` |
| `number` | 180 | Types a number from `min` to `max` |
| `emoji` | 134 | Picks a face, labeled by `options` |
| `this_or_that` | 133 | Picks one side of each of `pairs` |
| `ranking` | 120 | Puts `options` in order |
| `date` | 91 | Picks a date |
| `slider` | 87 | Moves a slider from `min` to `max` |
| `file_upload` | 51 | Attaches a file |
| `allocation` | 49 | Splits a total across `options` |
| `nps` | 37 | Picks 0 to 10 for how likely they are to recommend |
| `screenshot` | 36 | Attaches a screenshot |
| `dial` | 28 | Turns a dial to a value |

## Sectors

| Sector | Questions |
| --- | --- |
| general | 405 |
| saas | 403 |
| ecommerce | 372 |
| finance | 352 |
| hr | 326 |
| travel | 325 |
| education | 321 |
| healthcare | 319 |
| hospitality | 304 |
| events | 290 |
| mobile | 288 |
| realestate | 270 |
| agency | 266 |
| media | 253 |
| nonprofit | 246 |

## License and attribution

The questions are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can copy, adapt and use them, also commercially, as long as you credit the source:

> Survey Question Bank by Usertick (usertick.com), CC BY 4.0, https://usertick.com/en/survey-questions

The license covers the questions in this dataset. The guides on usertick.com stay under Usertick's terms of use.

Net Promoter®, NPS®, NPS Prism®, and the NPS-related emoticons are registered trademarks of Bain & Company, Inc., NICE Systems, Inc., and Fred Reichheld. Net Promoter Score℠ and Net Promoter System℠ are service marks of Bain & Company, Inc., NICE Systems, Inc., and Fred Reichheld.

## Updates

The files are generated from the question bank that usertick.com shows and change when it changes. The history is in the [GitHub repository](https://github.com/Usertick/survey-questions).
