# Project title
> Identity Profiles: Can the AI Provider Behind a Response Be Identified From Its Writing Style, And Is This Style Rewarded?

- **Student ID:** 24000111884
- **Repository:** M6006-ds2026-24000111884

The project lives in `project/`. The repository is the whole course folder:
`requirements.txt` and `.gitignore` are at the repository root, and the
week folders hold the lab notebooks.

## Research question
> **How distinctive is each AI provider's writing style, what makes it distinctive, and is that style what users reward?**

Hypotheses:

1. **H1:** The provider can be identified from the words of a response, above chance.
2. **H2:** Hand-made style features (length, structure, hedging, tone) of a response can identify the provider above chance, but less well than its  words, because much of a provider's identifying character is in its vocabulary.
3. **H3:** Provider-level differences in ratings will reduce after controlling for response style (suggesting style may matter as much as content).

This was not my first question. I started with "which language features of AI responses are associated with higher ratings, and does this differ across user groups?" (option A in the previous Data Preparation notebook). My early modelling showed language features didn't predict `if_chosen` well, most likely because what counts as a good response depends heavily on the person and the prompt. So I moved to option C of the new Notebook, which the data supports more cleanly (and also I've found to be a better and more relevant question, and one which the dataset is more suitable for).

## The real-world problem and who it affects
This problem arises becasue AI more than ever influences how we write, think and make decisions. Models tend to present ideas in consistent styles and framings, so repeated use may nudge people towards similar views, phrasing and decisions. These styles aren't random and are partly taught to models through human preference ratings, so what those ratings reward matters here.

To contribute towards understanding of this, I looked at if the provider behind a piece of text can be identified from the text alone, as then AI-generated content can be traced and audited without watermarks, but also, study into the particular social effects certain models may have may be supported, helping to inform how an 'identity profile' might be produced. Also, at a more human level, if users reward a provider's style rather than its substance, preference training may be spreading style as much as quality, which has social and even political dimensions, as *who* shapes this matters as well.

Stakeholders:

- **AI developers and alignment teams**, who collect preference ratings and train models on them.
- **Everyday users**, especially groups whose preferences are less likely to be represented among raters.
- **Educators and students, journalists and publishers, and businesses**, where AI-assisted writing is increasingly common and attribution matters, not only for accountability, but also where AI use is a positive, to understand *how* it may have played a role, its effect, and the ability to reproduce results.
- **Policymakers, regulators and auditors** concerned with AI governance, accountability and tracing AI-generated content.
- **Researchers** who build and evaluate preference datasets.

## Data
The project uses the **PRISM Alignment Dataset** by Hannah Rose Kirk and collaborators:
https://huggingface.co/datasets/HannahRoseKirk/prism-alignment

Kirk, H. R. et al. (2024). *The PRISM Alignment Project: What Participatory, Representative and Individualised Human Feedback Reveals About the Subjective and Multicultural Alignment of Large Language Models.* arXiv:2404.16019. https://arxiv.org/abs/2404.16019

PRISM collected feedback from a large, diverse pool of participants worldwide rather than a small group of annotators. Participants completed a survey, then had live conversations with a range of language models and rated each model's response. It has four tables:

| File | Rows | One row is |
|---|---|---|
| `survey.jsonl` | 1,500 | a participant (demographics, AI familiarity, stated preferences) |
| `conversations.jsonl` | 8,011 | a conversation (type, opening prompt, attribute ratings) |
| `utterances.jsonl` | 68,371 | one model's rated response to one prompt (21 models, 6 providers) |
| `metadata.jsonl` | 106,554 | one piece of text with automated screening flags (language, PII, moderation) |

**How to get it:**  
The Data Preparation notebook loads all four files directly from HuggingFace with `pd.read_json("hf://datasets/HannahRoseKirk/prism-alignment/...", lines=True)`, which needs an internet connection (and the `huggingface_hub` package for the `hf://` path). I've also provided the files if needed. The notebook then writes a cleaned modelling table, `Model Dataset.csv`, which the Modelling notebook reads.

**Licence:** human-written text (including prompts) is CC-BY-4.0. Model responses are CC-BY-NC-4.0 and must also follow the original model providers' licences - This project is non-commercial coursework.

The PRISM dataset codebook (`Dataset_Codebook.pdf`) was used to interpret each variable.

## Cleaning and preprocessing
All cleaning is in `Project Notebook 1 - Data Preparation.ipynb`. My principles/decisions included: to never overwrite the raw tables (work on `*_clean` copies), to flatten nested columns before analysing, to fix formatting but try not to change the meaning, and to document every decision.

**Quality checks before cleaning**
- Missing values per table - this including blanks stored as empty strings. Much of the "missing" data was really "not shown" (for example `lm_frequency_use` was only asked of people who had used a language model), sowas left as missing rather than filled, as this depended on prior questions that it would not make sense to fill such as asking frequency if not used.
- Key checks between tables, counting "orphan" rows whose linking ID does not exist in the parent table (was fine).
- Duplicates, scores outside 1 to 100, replies stored as `EMPTY STRING`, and turns with more than one chosen response (about 265, kept but flagged) - essentially anyhting that would not have made sense, and obscured the data.

**Survey**
- Dropped the `order_*` columns (the random order options were shown in).
- Flattened nested columns (religion, ethnicity, location, stated preferences, use cases) into prefixed columns, easier to organise.
- Made age an ordered category. The single "Prefer not to say" respondent for age became missing, since a group of one cannot be analysed.

**Conversations**
- Flattened `performance_attributes` and `choice_attributes` into `perf_*` and `choice_*` numeric columns. "N/A" ratings were left missing, not imputed because a participant choosing not to answer itself is them saying something.

**Utterances and language features**
- I checked scores were numeric and in a feasible range, tidied response text while keeping line breaks (for things like list structure), and marked empty replies so their features are missing rather than zero.
- Put together 18 simple, transparent style NLP features from each response: word count, average sentence length, questions, list items, paragraphs, bold text, headers, hedging rate, refusal wording, average word length, Flesch reading ease, "I" and "you" rates, exclamations, apologies, politeness, certainty words and prompt coverage (repeating of prompt instructions).
- The hedging and refusal word lists are English, so analysis was limited to English responses.

**Metadata**
- Flattened moderation flags into one `any_moderation_flag`, and used the manual PII check over the automated one wherever it exists (as the codebook specifies).

**Merging**
- **Ratings table** (one row per response): utterances + metadata (`one_to_one`), + conversations (`many_to_one`), + survey (`many_to_one`), using `validate=` and a row-count check so no rows are unintentially duplicated.
- **User table** (one row per participant): ratings put together per user first, then merged with the survey, so survey answers were not counted once per response (but by participant).

**Modelling table** (section 8)
- Only whole interaction turns where every response is English, not empty and scored, so every provider is compared on the same prompts.
- `huggingface_api` renamed "open-source", since it hosts nine different open models rather than being one company.
- Train/test split was fixed **by participant** (46,485 train, 20,215 test responses) in the first notebook (rather than using sklearn), plus a 5-fold cross-validation column, so nobody appears in both sets and to test model reliability.

## Descriptive statistics and visualisation
In Notebook 1, the visualisation section covers:
- **Who took part:** age, gender, education and region of participants.
- **Conversations:** type (unguided, values guided, controversy guided), turns per conversation and opening prompt length.
- **Screening:** detected language of responses and the share flagged for PII, moderation or empty replies.
- **Ratings:** score distributions for chosen vs not chosen responses, and attribute ratings. Scores cluster around 50 and 100, and the chosen response had the highest or joint-highest score in its turn 99.5% of the time.
- **Providers and models:** mean score by provider and model. Aleph Alpha scores far lower (about 34) than the others (63 to 72).
- **Language features and ratings:** longer responses score higher on average, but length, sentence count and list items rise together, so their separate effects cant be read from correlations alone.
- **Within-turn agreement:** most variation in scores is in the first turn, then converges in later turns.
- **Stated vs revealed priorities** and **group differences** by age, AI familiarity and region (explored as potential Qs).

Notebook 2 adds:  
- A **response style profile** heatmap of each provider
- confusion matrices 
- The difference in score when style is accounted for or not..  

Under the same instruction to keep answers to about 50 words:
- **Cohere** and **Google** write the longest answers (about 147 and 134 words) with the most list items; Google uses the most bold text and addresses the user most.
- **OpenAI** writes the shortest (about 48 words) and hedges the most.
- **Aleph** writes short, simple text, asks the most questions and rarely uses refusal wording.
- **Open-source** sits near the average on everything, as expected for a mix of nine models.

I also added the visualisations to the 'figures' folder.

## Analysis plan
All modelling is in `Project Notebook 2 - Modelling and Analysis.ipynb`, using scikit-learn. The aim is to understand *what* makes each provider recognisable, not just to maximise accuracy, so the models are simple and interpretable.

**Unit of analysis:** one model response. **Outcome:** `model_provider` (six classes); for H3, `score` (1 to 100). **Predictors:** the response's words (TF-IDF) and the 18 style features. The `perf_*` and `choice_*` columns are excluded because they are recorded after the rating and are not part of the response.

**Models**
1. **Baseline:** a `DummyClassifier` that always guesses the most common provider (this was open-source, at 38.9%).
2. **Style features only (H2):** standardised logistic regression with `class_weight="balanced"`.
3. **Words (H1):** TF-IDF on single words and word pairs (`min_df=5`), with logistic regression. The vocabulary is learned from training participants only, and `C` is chosen by cross-validation on the training participants, not the test set.
4. **Robustness checks:** refit with every provider and model name removed, to check the result is not just models naming themselves; and also a check for accuracy by response length.
5. **Linear regression (H3):** `score` from provider alone, then provider plus style features, comparing how much each provider's gap changes.

**Evaluation:** accuracy plus **macro F1** (where each provider counts equally, since classes were unbalanced), confusion matrices, 5-fold cross-validation by participant, plus R-squared for the regressions.

**Results so far (Presented):**

| Hypothesis | Result |
|---|---|
| **H1** | **Supported.** 78.7% test accuracy (macro F1 0.75) on unseen participants, against 38.9% by guessing. Barely changes with all names removed (78.6%). |
| **H2** | **Supported.** Style features reach 44.6% (macro F1 0.43). OpenAI, Cohere and Aleph are distinctive in formatting; Anthropic's identity profile is mostly in its wording. |
| **H3** | **Partly supported.** Style nearly doubles R-squared (0.07 to 0.13) and explains about 60% of Cohere's advantage, but little of Aleph's deficit, and OpenAI's and Anthropic's advantages grow slightly once style is included. |

**Main Limitations:** the models date from late 2023, so the identity profiles would need retraining for current versions. The classifier can also only choose between these six providers and also cant say "none of these", which matters for generalisability as it would mislead in the real world if the supplied text comes from provider not listed. 

Also:

- Open-source mixes nine models, so is not one specific provider (though this had advantages too) 
- Commercial APIs are said to add hidden system instructions, so part of a provider's "style" may come from those. 
- Responses were limited to about 50 words, and accuracy drops for shorter text (so longer responses would be better).
- Results are associations/correlations not causes. So they don't show changing a provider's style would *cause* a higher rating.

## How to run this

From the repository root: create and activate a virtual environment, then
`pip install -r requirements.txt`, then open the notebook in `project/`.

Shiny app has a link to a hosted dashboard in a text file in the folder.

## Use of AI (required)

My approach with AI for this module/project has been to write the code necessary to achieve my aim, then iteratively improve it with guidance from the AI tutor asking "how can this be more efficient/better/effective?". Then, with the guidance received, re-writing it myself whilst trying out various changes whilst I do this (to understand what is happening and how it works). I then repeat this process until, iteratively, it becomes more sophisticated, and I can understand how and why the final output is better and how it works, having learned this through constructing it. Essentially, thinking through wiriting the code (as with language).

Essentially, it is the use of AI as a coding partner to criticise and offer a new perspective/approach for my ideas. It is not use of AI to do the work, but instead to make it better. I used the tutor also to ask general qualitative questions about my notebook, such as to repeat back to me in practical terms finished code to ensure it does what I mean it to do, and to reflect my intentions, whilst also ensuring I do not miss errors I may have introduced (as I may only realise that once 'translated' back into human terms).

I have also used it for:
  - Automation - i.e. when using a block of code already written but adapting it to a new variable for the same application (and to ensure errors are not missed, such as forgetting to change one element but changing the rest, especially in cases where the code still runs but does something different).
- Formatting - for example I took my prior worded description of the dataset hierarchy to create a better, visual-text diagram for the introduction (listed below).
- Debugging - when errors occur, to figure out how to correct it.

Tools used:

- **- **Tool:** GitHub Copilot, Tutor agent (VS Code)
- **Model:** Auto-selected. Often a GPT model.
- **Used for:** (As mentioned before) inputting code I had written to ask how it could achieve the same thing in a better or more efficient way, then rewriting it myself and testing changes until I understood why the new version worked better; asking it to explain back what my code does in human terms to check it matched my intentions; automating replication of existing code blocks with new variables; plus debugging errors.
- **Examples:** asking how I could go over each dataset to check for dictionary columns, which I then wrote as the `dict_columns()` and `list_columns()` helpers; asking for a clearer way to name the key-check variables, which led to the "orphan"/"childless" naming in `key_check()`.
- **Not used for:** writing the analysis code or the markdown text of this README, choosing the research question or hypotheses, or deciding the modelling approach.

- **Tool:** Claude
- **Model:** Claude Sonnet 5.5 (free version)
- **Used for:** Critiquing my code and analysis choices and suggesting alternatives, as it could actually output code which I could test. For any code outputs, I tried to ask for code which was generic and applicable to the type of task I intended, so I could then write my own version and reconstruct it with my own data. This I believe is an effective way to learn a specific usecase of code that would take longer to learn otherwise, and meant I could understand what each part did by making changes of parameters, variables etc along the way (as mentioned above). Plus, this way I could retain control over which aspects of my data I wanted to use, and know exactly what was happening at each stage.

    Beyond this,, I used it as a soundboard, to discuss the research generally and to give me feedback on its direction. I could also query it on the original PRISM paper, to essentially retrieve relevant information reasonably quickly.

- **Examples:** 
   - Asking for a generic example of a grouped train/test split . I then wrote my own version using PRISM's `user_id` and cross-validation folds.
  - Discussing where the project was going after my first question (which language features predict ratings) gave weak, fairly obvious results. That discussion helped me decide to move to predicting the AI provider from the response text.
  - Asking about the PRISM paper to quickly find context for my results, for example that Aleph Alpha's models were instruction-tuned rather than built for conversation, that every model was told to keep answers to about 50 words, and that commercial APIs may add hidden system instructions. (This could then be checked against the paper itself).
  
- **Not used for:** 
  -  the research question itself, hypotheses or modelling approach (these were my own decisions in accordance to what we did in class, but discussed with it as a soundboard); writing the final code in my notebooks (most code produced to test things out didn't work initially anyway, as it created new variables i hadn't used), or any text in markdown.
