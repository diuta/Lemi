# Lemi

Lemi is an iPhone app that helps you decide what to cook. Pick a taste, a difficulty and a main ingredient, and it gives you one recipe.

<p>
  <img src="docs/lemi-1.webp" alt="Choosing a difficulty, main ingredient and taste" width="260">
  <img src="docs/lemi-2.webp" alt="The steps of a beef steak recipe" width="260">
</p>

We made it as a team of six at the Apple Developer Academy.

## What it does

- Picks a random recipe that matches your choices, out of 96 that ship with the app.
- Shows a swap for some ingredients, in case you don't have them.
- Suggests similar recipes if you want something else.
- Saves the recipes you like on your phone.

There is no AI in it. It filters a list of recipes.

## My part

I was the tech lead. I built the shared buttons and theme, the image cache and the recipe loader, and I merged the team's pull requests. I also redesigned the whole interface in Figma.

## Made with

Swift, SwiftUI, SwiftData and Figma.

## Run it

Open `Lemi.xcodeproj` in Xcode and run it on an iPhone or Simulator with iOS 26.4 or later.

## Known limits

- Recipe photos load from other websites, so they need internet and can disappear.
- There are no automated tests.

## Credits

Each recipe in `Lemi/Models/RecipeData.json` has a `link` to where it came from. The photos belong to the websites they load from.
