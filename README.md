# CraftMint (SkillCraft)

CraftMint is a B.Tech team project that explores how artisans in Odisha can showcase traditional crafts, reach buyers directly, and help visitors discover craft villages and workshops. The project was presented under the name SkillCraft.

![CraftMint homepage with traditional crafts and links to explore the collection or hire an artisan](docs/screenshots/homepage.png)

## What the prototype covers

| Area | Project scope |
| --- | --- |
| Artisan profiles | Showcase craft specializations, portfolios, and the stories behind the work. |
| Marketplace | Help buyers discover products and connect with the artisans who make them. |
| Craft tourism | Help visitors find craft villages and workshops through a map-based discovery flow. |
| Saree authenticity checker | Accept a photo of a Sambalpuri saree and return a classification with a confidence score. |

The team also designed a commission and job discovery module. The SkillCraft presentation proposed live demonstrations and QR-linked craft stories as ways to expand the platform.

## How the authenticity checker works

The project report describes an image upload flowing from the web app through a Node.js/Express API to a Python/Flask inference service. The service resizes and normalizes the image before a TensorFlow/Keras convolutional neural network predicts one of three labels: **Original**, **Possibly Authentic**, or **Fake**. The frontend returns the prediction and confidence to the user.

The score is a prototype signal for Sambalpuri saree images. Photo quality, lighting, and the variety of examples in the training data affect the result.

## Screenshots

### Shop by category

![CraftMint shop categories for paintings, terracotta, jewelry, and textiles](docs/screenshots/shop-categories.png)

### Cultural tourism

![Craft tourism listings for the Raghurajpur Heritage Walk and the Silver Filigree Masterclass](docs/screenshots/craft-tourism.png)

### Subscription plans

![CraftMint prototype showing Basic, Artisan Pro, and Business plans](docs/screenshots/subscription-plans.png)

### Crafty AI Assistant

<img src="docs/screenshots/crafty-assistant.png" alt="Crafty AI Assistant chat panel with an Odisha heritage greeting" width="360">

## Project status

This repository is a portfolio case study based on the team’s project report and presentation. The report documents the prototype and its technical design. The source code, model weights, and training dataset are needed to reproduce the system.

## Team

Tanmaya Kumar Parida, Tarabati Mallick, Snehasish Acharya, and PritiSwagat Behera.
