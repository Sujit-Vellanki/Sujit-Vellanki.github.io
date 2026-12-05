---
name: Tall Players Hit More Aces. Do They Win More?
tools: [Python, Altair, vega-lite]
image: assets/pngs/tennis_height_aces.png
description: A look at how height, court surface and aces shape men's pro tennis from 2021 to 2025.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# Tall Players Hit More Aces. Do They Win More?

**By Sujit Vellanki**

If you watch men's tennis for a few minutes you will hear the word "ace." An ace is a serve so good that the other player can't even touch it. The point is over in one shot. Commentators love to say that tall players have an unfair edge here because they hit the ball from higher up. I wanted to see if the numbers back that up. I also wanted to know if all those aces actually turn into wins.

To find out I used every men's tour level match from 2021 to 2025. That is 14,656 matches. Each match tells us how tall both players are, what court they played on and how many aces each one hit. I turned that into **aces per 100 serves**. If a player has 10 aces per 100 serves, one out of every ten of his serve points was untouchable.

## The main chart: height, surface and aces

<vegachart schema-url="{{ site.baseurl }}/assets/json/tennis_height_aces.json" style="width: 100%"></vegachart>

**How to use it:** the top chart splits players into six height groups (left to right) and three court types (top to bottom). Each box shows the aces per 100 serves for that group. The brighter the color, the more aces. Dark purple means few aces and bright yellow means a lot. **Click any box** and the bottom chart will only show the players in that group. Each dot is one player on one surface. Further right means more aces and higher up means more matches won. Dots above the dashed line won more than half their matches. Hover over a dot to see who it is. Click an empty spot to go back to every player.

The pattern in the top chart is hard to miss. On every surface the boxes get brighter as players get taller. On hard courts, players under 180 cm hit about 5 aces per 100 serves. Players 200 cm and taller hit almost 18. That is more than three times as many free points. John Isner, who is 208 cm tall, hit about 24 aces per 100 serves on hard courts and grass. Nearly one in four of his serve points were over before his opponent could react.

But click around the bottom chart and the story gets more interesting. Being an ace machine does not guarantee winning. Plenty of tall players with huge ace numbers win only about half of their matches. On clay some of the best results come from shorter players who barely hit any aces. Sebastian Baez is 170 cm and hit only about 2 aces per 100 serves on clay, yet he won 63% of his clay matches. When I measured how closely aces line up with winning, the link was moderate on grass, weak on hard courts and almost zero on clay. Aces help, but there is a lot more to tennis than the serve.

## Context: is this just a men's thing?

To check if height matters the same way for women, I ran the same numbers on the women's (WTA) tour for the same years. I grouped players by height and pooled all their serve points together.

<vegachart schema-url="{{ site.baseurl }}/assets/json/tennis_atp_vs_wta.json" style="width: 100%"></vegachart>

Both lines climb as players get taller, so the height effect is real on both tours. The most surprising part is where the lines overlap. Men and women who are 180 to 184 cm tall hit almost the same number of aces (5.9 vs 5.7 per 100 serves). So a lot of the gap between men's and women's ace numbers comes from the fact that men are taller on average. There are just very few women over 185 cm, so the pink line stops early.

## Context: why clay is different

The main chart showed that every height group hits fewer aces on clay. This chart shows the same thing for all ATP serves combined.

<vegachart schema-url="{{ site.baseurl }}/assets/json/tennis_surfaces.json" style="width: 100%"></vegachart>

Clay is a soft, gritty surface. When the ball hits it, it slows down and bounces higher. That gives the returner an extra moment to get a racket on it. Grass is the opposite. The ball skids and stays low so it is very hard to return. That is why players hit 9.5 aces per 100 serves on grass but only 5.2 on clay. That's almost double. It also explains the main chart. On clay even the tallest servers lose some of their edge, so long rallies and steady play decide more matches.

## What it all means

Height really is a serving weapon. Taller players hit more aces on every court and on both tours. But aces are only one part of the game. The court can take away a big serve, and many shorter players win by being better at everything else. Next time a commentator says a tall player has an unfair advantage, the honest answer is: on his serve, yes, but not always on the scoreboard.

## Sources and notes

* **Main data:** Jeff Sackmann, ATP match data (tennis_atp), 2021 to 2025 seasons, CC BY-NC-SA 4.0. The original repo (github.com/JeffSackmann/tennis_atp) went offline, so I used the archive copy with the same files: [ATP files](https://github.com/Aneeshers/tennis-sackmann-archive/tree/main/atp).
* **Context data:** Jeff Sackmann, WTA match data (tennis_wta), 2021 to 2025 seasons, CC BY-NC-SA 4.0. Archive copy: [WTA files](https://github.com/Aneeshers/tennis-sackmann-archive/tree/main/wta).
* **All three charts were made by me** in Python with Altair. The code for every chart is in the analysis notebook linked below. The heatmap uses the viridis colormap because it's made for ordered numbers and is easy to read on a dark background. The surface colors are the same in every chart (blue = hard, orange = clay, green = grass).
* Only players with at least 10 matches on a surface are in the main chart (20 matches for the men vs women chart). Matches missing serve stats and a few impossible heights were removed.

<div class="left">
{% include elements/button.html link="https://github.com/Aneeshers/tennis-sackmann-archive/tree/main/atp" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/Sujit-Vellanki/Sujit-Vellanki.github.io/blob/main/python_notebooks/fp3_tennis_analysis.ipynb" text="The Analysis" %}
</div>
