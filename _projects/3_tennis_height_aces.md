---
name: Taller Players Tend to Hit More Aces, but Does It Help with Winning?
tools: [Python, Altair, vega-lite]
image: assets/pngs/tennis_height_aces.png
description: How height, court surface and aces play out in men's pro tennis from 2021 to 2025.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

<style>
vegachart { display: block !important; text-align: center; }
#vg-tooltip-element { background: #26292b !important; color: #e8e8e8 !important; border: 1px solid #45494c !important; }
#vg-tooltip-element table tr { background: transparent !important; }
#vg-tooltip-element table tr td.key { color: #a8adb0 !important; }
#vg-tooltip-element table tr td.value { color: #ffffff !important; }
</style>

# Taller Players Tend to Hit More Aces, but Does It Help with Winning?

**By Sujit Vellanki**

If you watch a tennis match you will hear the term ace being used a lot. An ace is when a player serves and the other guy can't even touch the ball. It is essentially a free point as you don't have to keep rallying with your opponent to win the point. You hear people say all the time that tall players have it easy because they hit the serve from higher up. I wanted to see if that's actually true. Does it help them win matches or is it just a cool stat?

I used every men's pro tour match from 2021 to 2025 (that's about 14,656 matches). For each match the data has how tall both players are, what court they played on and how many aces they hit. I turned that into **aces per 100 serves**. So if a player has 10 aces per 100 serves, 1 out of every 10 of his serve points ended right away.

## Height vs Surface vs Aces

<vegachart schema-url="{{ site.baseurl }}/assets/json/tennis_height_aces.json" style="width: 100%"></vegachart>

**How to use it:** the top chart splits players by 6 height groups and 3 court types. Tennis is played on hard courts, clay and grass. Each box shows aces per 100 serves for that group. Brighter means more aces, so dark purple is low and bright yellow is high. **Click any box** and the bottom chart only shows the players in that group. Each dot is one player on one surface. Further right means more aces and higher up means he won more matches. Dots above the dashed line won more than half their matches. Hover over a dot to see who it is. Click empty space to go back to everyone.

On every surface the boxes get brighter as players get taller. On hard courts players under 180 cm hit about 5 aces per 100 serves. Players 200 cm and up hit almost 18. That's more than 3 times as many free points. John Isner is 208 cm and he hit about 24 aces per 100 serves on hard courts and grass. That means almost 1 in 4 of his serve points were over before the other guy could even react.

The bottom part is way more interesting. Hitting a ton of aces doesn't mean you win. A lot of tall players with huge ace numbers only win about half their matches. On clay some of the best records come from shorter guys who barely hit any aces. Sebastian Baez is 170 cm and only hit about 2 aces per 100 serves on clay, but he still won 63% of his clay matches. When I checked how closely aces line up with winning, the link was decent on grass, weak on hard courts and basically zero on clay. So aces help, but there's a lot more to tennis than just the serve.

## Does this happen on the women's tour?

I ran the same numbers on the women's tour (WTA) for the same years to see if height matters the same way. Here I grouped players by height and added up all their serves across every surface.

<vegachart schema-url="{{ site.baseurl }}/assets/json/tennis_atp_vs_wta.json" style="width: 100%"></vegachart>

Both lines go up as players get taller, so height helps on both tours. Men and women who are 180 to 184 cm hit almost the same number of aces (5.9 vs 5.7 per 100 serves). So a big reason men hit more aces is just that they're taller on average. There aren't many women over 185 cm, which is why the pink line stops early.

## Clay is different

The main chart showed that every height group hits fewer aces on clay. This chart shows the same thing for all men's serves combined.

<vegachart schema-url="{{ site.baseurl }}/assets/json/tennis_surfaces.json" style="width: 100%"></vegachart>

Clay is a much softer and slower surface. The ball slows down and bounces higher when it lands, so the returner gets an extra split second to get a racket on it. Grass is the opposite. The ball skids and stays low so it's really hard to get back. That's why players hit 9.5 aces per 100 serves on grass but only 5.2 on clay. That's almost double. It also explains the main chart. On clay even the tallest servers lose some of their edge, so long rallies and being consistent decide more matches.

## Does it make a difference?

Being tall really does help your serve. Taller players hit more aces on every court and on both tours. But aces are only one part of the game (I will say they are one of the most important parts of tennis). The court can take away a big serve, and a lot of shorter players win by just being better at everything else. So whenever someone says that a tall player has an unfair advantage, it is only partially true.

As someone who has played tennis my entire life, I can say the data does back up the assumptions I have had about taller players. Being tall helps with aces and with the overall construction of a tennis point, but being too tall can lead to negatives in other areas. Taller players tend to be slower getting to short balls, have worse groundstrokes (I think this is partly because of where you have to hit a tennis ball in proportion to your body, which can cause more issues for taller players) and are worse at the net (not overheads though, because that is almost like hitting a serve in the middle of the point). Being a well-rounded player matters way more at the higher levels of tennis than being super tall and getting a lot of aces. Being tall definitely helps at pretty much every level of tennis, but the advantage gets smaller towards the top level. Tall players will always have an advantage on their own serve.

## Sources and notes

* **Main data:** Jeff Sackmann, ATP match data (tennis_atp), 2021 to 2025 seasons, CC BY-NC-SA 4.0. The original repo (github.com/JeffSackmann/tennis_atp) went offline, so I used an archive copy with the same files: [ATP files](https://github.com/Aneeshers/tennis-sackmann-archive/tree/main/atp).
* **Context data:** Jeff Sackmann, WTA match data (tennis_wta), 2021 to 2025 seasons, CC BY-NC-SA 4.0. Archive copy: [WTA files](https://github.com/Aneeshers/tennis-sackmann-archive/tree/main/wta).
* **I made all 3 charts myself** in Python with Altair. The code for every chart is in the analysis notebook linked below. The heatmap uses the viridis color scale because it's made for numbers that go from low to high and it's easy to read on a dark background. The surface colors are the same in every chart (blue is hard, orange is clay, green is grass).
* The main chart only counts players with at least 10 matches on a surface (20 matches for the men vs women chart). I took out matches with no serve stats and a few heights that were obviously wrong.

<div class="left">
{% include elements/button.html link="https://github.com/Aneeshers/tennis-sackmann-archive/tree/main/atp" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/Sujit-Vellanki/Sujit-Vellanki.github.io/blob/main/python_notebooks/fp3_tennis_analysis.ipynb" text="The Analysis" %}
</div>
