# Prompt Engineering Case Study: Tradeshow Freight Checklist

The same request sent to an LLM twice: once as a one-line prompt, once with context and constraints. The improved prompt turned a generic 69-item checklist into a 10-item list that a warehouse crew can actually use.

## The problem

In tradeshow freight, crated monitors often arrive late or with cracked screens, because LTL trucks move cargo between terminals several times. A clear pre-shipment checklist catches problems before the truck leaves, not on the show floor.

## Prompt 1: basic

> Make a checklist for shipping tradeshow equipment.

**Result:** 69 generic items, from tablecloths to giveaways. Almost none of it applied to monitors.

![Basic prompt and output](screenshots/1-basic-prompt.jpg)

## Prompt 2: improved

> I'm an A/V engineer at a tradeshow production company. We ship crated 55" to 98" monitors by LTL freight from our Chicago shop to shows in Las Vegas, Orlando and New York, and we keep running into cracked screens and late deliveries. Write a pre-shipment checklist for our warehouse crew. Keep it under 150 words, use no more than 10 checkboxes grouped under short headings, write in plain, direct language a new hire can follow, and end with one line on who signs off before the truck leaves.

**Result:** 10 monitor-specific checks under three headings (Screen & Crate, Labeling & Documentation, Freight & Dispatch), ending with a clear sign-off: the warehouse lead inspects and signs the bill of lading.

![Improved prompt](screenshots/2-improved-prompt.jpg)
![Improved output](screenshots/3-improved-output.jpg)

## What made the difference

| Technique | In the prompt |
|---|---|
| Role and context | "I'm an A/V engineer at a tradeshow production company" |
| Specific scope | 55" to 98" monitors, LTL freight, three destination cities |
| The actual problem | Cracked screens and late deliveries |
| Audience | A new hire on the warehouse crew |
| Hard limits | Under 150 words, 10 checkboxes or fewer, short headings |
| Required ending | One line on who signs off |

## Risks and safeguards

- **Accuracy:** an LLM can confidently skip a step or invent a carrier rule. A warehouse lead should review and approve any AI-written checklist before it's used.
- **Privacy:** bills of lading and packing lists contain client names and show addresses. Crews should use one company-approved AI tool and remove client details before pasting anything in.

## About

Created by Brian Dixon as the final project for an applied AI course at Harper College, Fall 2026. Tool used: ChatGPT (free tier).
