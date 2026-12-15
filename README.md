# DS4200 Project Group 11: What Makes a Michelin Restaurant?

**Group members:** Nora Harr, Rania Khan, Gabriella Schwarz

**Project website link:** https://noralisaharr.github.io/ds4200_project/

Our project looks at patterns in Michelin-recognized restaurants in the United States: where they are, whether a higher price tier can "buy" a star, how Michelin describes them, and which cuisines get the most stars. We use the Michelin Guide dataset from Kaggle (scraped by Jerry Ng) and limit it to the 1,847 restaurants in the US.

## Design ideas

1. **Interactive Map**
   The map comes first to show the overall scope: Michelin-starred restaurants cluster in a few metro areas. The marks are state outlines and points, with position (longitude and latitude) and color for cuisine group. Users can filter by stars, isolate a cuisine, hover for details, and zoom and pan.

2. **Sorted Bar Chart with Brush and Link**
   This chart adds the exact state counts the map can't show. The mark is bar, and the channels are horizontal and vertical position. Brushing states updates linked charts of the top 10 cities and cuisine groups.

3. **Sankey Diagram**
   To ask whether price can buy a star, this chart traces restaurants from award to price tier to cuisine group. Band width encodes the number of restaurants, and color matches the star and cuisine colors used in the other charts.

4. **Faceted Word Clouds**
   These compare how Michelin describes restaurants by award level (Bib Gourmand and 1 to 3 stars) and by cuisine group. The mark is text, font size encodes word frequency, and faceting makes the groups easy to compare side by side.

5. **Stacked Bar Chart**
   The final chart counts starred restaurants in each cuisine group, sorted from most to least. The mark is bar, with position for count and cuisine group and color for star level, so it shows both totals and which cuisines reach the top tiers.

## Feedback from the peer review

We received 60 peer reviews. Overall ratings were positive (most rated the project 8–10 out of 10 and the presentation 4–5 out of 5). The main feedback was:

- **Map:** The points were too clustered in cities like New York, San Francisco and Los Angeles to read, and reviewers wanted to zoom and pan. The legend was cut off and the filter buttons were too faint.
- **Word cloud:** This was the most common critique. Generic words like "room" and "kitchen" still dominated even though we said we had removed them, and word size is hard to compare precisely. Several reviewers suggested splitting the cloud by star level.
- **Price heatmap:** It was too small, it showed raw counts with no labels or tooltips, and it did not directly answer "Can price buy a star?"
- **State bar chart:** It was a static image with no exact counts, it repeated what the map showed, and it should be linked to the map.
- **Colors and design:** The color scheme was not consistent across charts, the text column was too narrow, and the gray text was hard to read.
- **Text:** The cuisine section still described an older word cloud version, the California and New York counts were reversed, and the site had no conclusion section.

## Changes we made

- Added brush and link interaction to chart 2: selecting states updates linked top-10 cities and cuisine group charts.
- Made the points larger in chart 1, and added scroll-to-zoom, drag-to-pan and double-click-to-reset.
- Turned the price heatmap into a Sankey diagram of award, price tier and cuisine group, with hover counts.
- Split the word clouds by award level and by cuisine group, added a Bib Gourmand cloud to compare against the starred ones, and removed more generic filler words (like "well" and "may").
- Made the cuisine groups in chart 5 consistent with those in chart 1, and used one color palette across the site: cuisine colors for cuisine groups and star colors for star levels.
- Fixed text that did not match the charts (the cuisine section description and the California and New York counts), and added a conclusion and section navigation. The conclusion now answers the accessibility question from the introduction directly.

## Feedback we did not change

- **Comparing against restaurants without Michelin recognition, or showing the percentage of restaurants that earn a star:** Our dataset only includes restaurants Michelin already recognizes, so we do not have totals for all restaurants. We note this in the text instead of claiming that price causes a star.
- **Replacing the word cloud with a bar chart:** We kept the word clouds on purpose. That section is meant to be exploratory, giving a quick feel for how Michelin describes restaurants, not a precise comparison of word counts, and we say this on the site. Word clouds also show many distinctive words per group at once. Faceting them by star level and cuisine group made the comparisons the reviewers asked for possible.
- **Removing the state bar chart because it repeats the map:** We kept it because it gives exact counts the map cannot. Linking it to the city and cuisine charts now lets it add new information.
- **Expanding beyond the US:** We kept a US scope so the data stays relevant to our location and a manageable size.

## AI Disclosure

We used AI tools, including Claude, at several points in the project to help us with efficiency. AI enabled us to improve overall readability, acessibility, design, and effectiveness of the site which was extremely useful.

- **Peer review:** Claude summarized the 60 peer reviews into the main themes listed above and helped us decide which changes were worth making.
- **Interactivity:** Claude helped write the JavaScript that adds scroll-to-zoom, drag-to-pan and double-click-to-reset to the map, since Altair cannot make a map projection zoomable on its own. It also helped with the brush and link between the state, city and cuisine charts.
- **Design:** Claude helped make the site look consistent: a shared font and text sizes for all of the charts, one color palette for cuisine groups and star levels across the charts, the section navigation bar, and the layout and readability changes in `style.css`.
- **Accessibility:** Claude helped add screen reader labels, such as alt text for the word clouds and readable labels for the star filter buttons on the map.
- **Fact-checking the text:** Claude checked every number and claim in the chart descriptions and conclusion against the data in the exported charts, and flagged captions that still described older versions of the charts.

We chose the questions to ask and the charts to make, made decisions about how we cleaned the data, and wrote much of the website analysis ourselves. We also reviewed and checked over AI-suggested changes before adding it to the site.
