## Summary

# FridgeChef: Zero-Waste Recipe Generator

## Your idea in a nutshell
FridgeChef is a mobile app that scans the ingredients you already have in your fridge or pantry and suggests quick, balanced recipes to reduce household food waste.

## Background
* **The problem:** Households throw away a large amount of edible food every week simply because people don't know how to combine leftover ingredients.
* **Personal motivation:** Cooking after a long day is stressful, and deciding what to make with random leftover items often leads to ordering takeout instead.
* **Why it matters:** Reducing food waste saves money for families and lowers unnecessary carbon emissions from food production.

## Data and AI techniques
* **Data sources:** Open-source recipe databases (such as Recipe1M+), nutritional tables, and user-uploaded photos of ingredients.
* **AI techniques:** Image classification (convolutional neural networks) to recognize ingredients from photos, combined with optimization and recommendation algorithms to match available items with recipes based on expiration dates.

## How is it used
* **Context & Users:** Used at home via a smartphone app before cooking or grocery shopping. Users snap a photo of their open fridge or type in a few ingredients.
* **People affected:** Everyday home cooks, students, and families looking to save money and eat sustainably.

## Challenges
* The AI may struggle to identify packaged foods with obscured labels or estimate exact quantities (e.g., whether there is enough milk left).
* Dietary allergies require strict rule-based filtering so the model never suggests unsafe ingredients.

## What next
* Integrate barcode scanning for exact expiration date tracking and connect with local grocery store APIs to suggest a single missing ingredient to complete a meal.

## Acknowledgments
* Final project idea for the [Building AI](https://elementsofai.com) course by the University of Helsinki and MinnaLearn.
# readme
