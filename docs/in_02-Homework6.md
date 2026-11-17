
# Lab 6 - Regression and spatial residuals {.unnumbered}

<style type="text/css">
/* ── Smaller code font─────────────────────────────── */

code {
  font-size: 0.95em; /* inline code */
}
pre code {
  font-size: 0.9em; /* block code chunks */
}

/* ── Default accordion (blue) ─────────────────────────────── */
body {
  counter-reset: li; /* initialize counter named li */
}

h1 {
  font-family:Arial, Helvetica, sans-serif;
  font-weight: bold;
  margin-top: 20px;
}

h2 {
  font-family:Arial, Helvetica, sans-serif;
  margin-top: 20px;
}

h3 {
  font-family:Arial, Helvetica, sans-serif;
  font-weight: bold;
}


/* ── Default accordion (blue) ─────────────────────────────── */
details {
  border: 1px solid #1d91c0;
  border-radius: 6px;
  margin: 1.5em 0;
  font-family: Arial, Helvetica, sans-serif;
  background-color: #FAFAFA;
  padding: 0;
  box-shadow: 1px 1px 3px rgba(0,0,0,0.05);
}

summary {
  display: block;
  padding: 7px 10px;
  font-size: .95em;
  color: #0f2c4d;
  background: rgba(34,94,168,0.1);
  border-bottom: 2px solid #225ea8;
  border-radius: 6px 6px 0 0;
  cursor: pointer;
  transition: background-color 0.2s;
}

summary:hover {
  background-color: rgba(34,94,168,0.2);
}

summary:focus-visible {
  outline: 2px solid #1d91c0;
  outline-offset: 2px;
}

/* ── Help accordion (amber variant) ─────────────────────────────── */
/* ── Help accordion (purple variant) ─────────────────────────────── */
details.help {
  border: 1px solid #6A4C93; /* violet border */
}

details.help summary {
  color: #36264B;                           /* darker violet text */
  background: rgba(138,109,181,0.35);       /* violet background */
  border-bottom: 2px solid #6A4C93;
  font-size: .95em;
}

details.help summary:hover {
  background-color: rgba(138,109,181,0.5);  /* stronger violet on hover */
}

details.help summary:focus-visible {
  outline: 2px solid #6A4C93;
  outline-offset: 2px;
}

/* Body wrapper (shared by all accordions) */
.details-body {
  padding: 12px 16px;
  background-color: #FFFFFF;
  color: #1A1A1A;
}

.details-body > :first-child { margin-top: 0; }
.details-body > :last-child  { margin-bottom: 0; }

.details-body p { margin: 0.5em 0 0.25em; }
.details-body p + ul { margin-top: 0; }

.details-body ul {
  padding-left: 1.5em;
  margin: 0 0 0.5em;
  list-style-position: outside;
}

.details-body ul li { margin-bottom: 0.3em; }


/* ── Section heading ─────────────────────────────────────────────── */

.help-heading {
  border-bottom:2px solid #000;
  background:rgba(138, 109, 181, 0.35);
  color: #000  ;
  padding: 6px 12px;
  border-radius: 4px;
  margin-top: 1.5em;
  font-family: Arial, Helvetica, sans-serif;
  font-size: 1em;
}

.lab-section-heading {
  border-bottom:2px solid #317EAC;
  background:rgba(49, 126, 172, 0.1);
  color: #000  ;
  padding: 6px 12px;
  border-radius: 4px;
  margin-top: 1.5em;
  font-family: Arial, Helvetica, sans-serif;
}

/* ── Exercise format ─────────────────────────────────────────────── */

ol {
  margin-left:0; /* Remove the default left margin */
    padding-left:0; /* Remove the default left padding */
}
ol > li {
  position:relative; /* Create a positioning context */
    margin:0 0 10px 2em; /* Give each list item a left margin to make room for the numbers */
    padding:10px 80px; /* Add some spacing around the content */
    list-style:none; /* Disable the normal item numbering */
    border-top:2px solid #317EAC;
  background:rgba(49, 126, 172, 0.1);
}
ol > li:before {
  content:"Exercise " counter(li); /* Use the counter as content */
    counter-increment:li; /* Increment the counter by 1 */
    /* Position and style the number */
    position:absolute;
  top:-2px;
  left:-2em;
  -moz-box-sizing:border-box;
  -webkit-box-sizing:border-box;
  box-sizing:border-box;
  width:7em;
  /* Some space between the number and the content in browsers that support
  generated content but not positioning it (Camino 2 is one example) */
    margin-right:8px;
  padding:4px;
  border-top:2px solid #317EAC;
  color:#fff;
    background:#317EAC;
    font-weight:bold;
  font-family:"Helvetica Neue", Arial, sans-serif;
  text-align:center;
}
li ol,
li ul {margin-top:6px;}
ol ol li:last-child {margin-bottom:0;}

.oyo ul {
  list-style-type:decimal;
}

hr {
  border: 1px solid #357FAA;
}


/* ── Boxes and colors ─────────────────────────────────────────────── */


div#boxedtext {
background-color: rgba(86, 155, 189, 0.2);
padding: 20px;
margin-bottom: 20px;
}


div#boxgreen {
  margin-top: 20px;
  margin-bottom: 20px;
  color: #000; /* darker, but still in the a1dab4 hue family */
  border: 2px solid #3B7F5B;
  padding: 10px 10px;
  background-color: rgba(161, 218, 180, 0.35);
  border-radius: 5px;
}

div#boxteal {
  margin-top: 30px;
  margin-bottom: 30px;
  color: #1B6E77; /* deeper tone of #41b6c4 */
  border: 1px solid #1B6E77;
  padding: 10px 10px;
  background-color: rgba(65, 182, 196, 0.35);
  border-radius: 5px;
}

div#boxblue {
  margin-top: 30px;
  margin-bottom: 30px;
  color: #225ea8;
  border: 1px solid #225ea8;
  padding: 10px 10px;
  background-color: rgba(34, 94, 168, 0.2);
  border-radius: 5px;
}

div#boxviolet {
  margin-bottom: 30px;
  color: #6A4C93; /* terracotta */
  border: 1px solid #6A4C93;
  padding: 10px 10px;
  background-color: rgba(138, 109, 181, 0.1); /* softer fill */
  border-radius: 5px;
  font-size: .95em;
}

div#boxamber {
  margin-top: 30px;
  margin-bottom: 30px;
  color: #A66A1F; /* darker amber for text + border */
  border: 1px solid #A66A1F;
  padding: 10px 10px;
  background-color: rgba(217, 145, 39, 0.25); /* deeper but balanced fill */
  border-radius: 5px;
  font-size: .95em;
}


</style>





## About the lab {.unnumbered}

### Lab aim {.unnumbered}

In this lab you will build your first regression model with census data, then use the maps and statistics from Project 2 to find out where your model goes wrong.

By the end of the lab you will be able to:

- Download census data for any US city with `tidycensus`.
- Clean the data so that it works with Moran's I, LISA and Getis-Ord.
- Fit and interpret a simple linear regression model.
- Map the model's mistakes (its residuals) and test them for spatial autocorrelation.

<br>

<p class="comment">

::: {#boxgreen}
- **This is a TWO WEEK LAB (only one class period) - THE DEADLINE IS THE END OF THE THANKSGIVING BREAK**

- See [the Canvas page](https://psu.instructure.com/courses/2465664/assignments/18709073) for assignment guidelines.Expect it to take the 2 hours of in class lab time, plus about another 3-4 hours of your own time

- This is worth 25 points and you can drop your 2 lowest scores out of the 7 labs

- You must submit an `.Rmd` file and its associated `.html` file.
:::

<br>

::: {#boxblue}
**Getting help**

- Samrin (and often Dr G) will be present during your lab sessions.
  This is the easiest way to get help!

- Dr G AND Samrin have weekly office hours and genuinely enjoy helping you with R.

- You may send a Canvas message to Samrin or Dr G.
:::

<br>

::: {#boxteal}
**How to read these instructions**

- **Bold bullets with a code like [5A] are things you need to do.** They match the headings in your lab template.

- *Text in italics, and anything inside an expandable box, is information.* Read it when you need it. You don't need to copy it into your report.
:::

------------------------------------------------------------------------

<br><br>

## PART A: EXPERIMENT OVERVIEW {.unnumbered}

**Is education worth it?**

Your lab template already contains this section. Read it so that you know what you are testing.

- **Question:** I believe that the percentage of people (aged 15+) in a census tract who have an income of at least \$75,000 can be predicted by the percentage of people (aged 25+) who hold a bachelor's degree or higher.

- **Response variable:** The percentage of people (aged 15+) per census tract who have an annual income of at least \$75,000.

- **Predictor variable:** The percentage of people (aged 25+) per census tract who hold a bachelor's degree or higher.

- **Study area:** The City of Chicago, Illinois.

<br>

::: {#boxgreen}
**Dr G's examples use different variables to yours**

In Parts D and E, my example code asks a different question: *can the percentage of workers who work from home be predicted by the percentage of households with broadband?*

- My response: `percent_workhome`.   Your response: `percent_income_gt75`
- My predictor: `percent_housebroadband`.   Your predictor: `percent_BAdegree`

When you copy my code, change the variable names, titles and labels to match your experiment. My numbers and my conclusions will not match yours.
:::

------------------------------------------------------------------------

<br><br>

## PART B: SET-UP {.unnumbered}

**Before Step 1, set up your project in the same way as previous labs.**

- Make a Lab6 subfolder inside your GEOG364 folder.

- Go to Canvas and download the lab report template AND the file `DrGAutocorrelation_Functions.R`. Put both of them in your Lab6 folder.

- Open R-Studio and make a New Project in the existing Lab6 folder ([Instructions here if needed: Project Tutorial](#T1_Projects)).

- Open the lab report template from the files tab and replace YOUR_EMAILID with your email ID.

- Press knit to check that the template works before you add anything. *The template uses the `rmdformats` package from Project 2. If knitting fails, install any package it says is missing.*

<br>

### STEP 1: Set overall parameters {.unnumbered}

- **[1A] Load the libraries**

  - In your report, add a code chunk under the 1A heading.

  - Copy the code below into it and run it. If you are missing a library, install it and try again ([Instructions here: Packages tutorial](#T2_Libraries_install)).

    
    ``` r
    library(tidyverse)   # data wrangling and plots
    library(tidycensus)  # download census data (needs a census API key)
    library(tigris)      # download census boundaries
    library(sf)          # spatial data
    library(sfdep)       # neighbours, LISA and Getis-Ord
    library(tmap)        # maps
    library(plotly)      # interactive plots
    library(olsrr)       # regression summaries and residual plots
    library(dplyr)       # regression summaries and residual plots
    ```

  - *You will see `dplyr::` in front of some commands in this lab, for example `dplyr::select()`. Several packages have a command called `select` or `filter`. Writing `dplyr::` first means "use the version from the dplyr package", which is the one loaded by the tidyverse.*

<br>

- **[1B] Load Dr G's functions** <br> *You can save your own commands in R (think of them as recipes). I have written some that make Moran scatterplots, LISA maps and Getis-Ord maps in one line each. They are stored in the file `DrGAutocorrelation_Functions.R`.*

  - Check that `DrGAutocorrelation_Functions.R` is in your Lab6 folder and that you are running your Lab6 project.

  - Add a code chunk under the 1B heading, copy this line into it and run it.

    
    ``` r
    source("DrGAutocorrelation_Functions.R")
    ```

  - *Your Environment tab will now contain a long list of functions. This is normal. Your data will still appear at the top of the list, so scroll up to find it.*

<br><br>

### STEP 2: Get/install a Census API key {.unnumbered}

The US Census Bureau lets you download its data directly into R. To do this you need a free "API key".

<details>

<summary>What is an API key? Expand to read more</summary>

<br>

- An API (Application Programming Interface) is a way for one computer program to ask another for data. Here, R asks the Census Bureau's computers for the numbers you want, so you don't have to download spreadsheets by hand.

- An API key is a long password made of letters and numbers. It tells the Census Bureau who is asking for data.

- Your key is personal. Treat it like a password and keep it out of your report.

<br>

</details>

<br>

- **[2A] Get a key**

  - Go to <https://api.census.gov/data/key_signup.html>. You can use Penn State as the organisation.

  - In a few minutes you will get an e-mail with your key. Click the link in the e-mail to activate it.
  
  - If this fails, look at your spam, try your personal mail - and if its really not appearing, try without it, If you still have no luck, talk to Dr G and she can download the data for you.

<br>

- **[2B] Install your key** <br> *You only need to do this once on each computer. You should not add anything to your report in this step.*

  - Copy the line below into the CONSOLE (not your report), replace the text in quotes with your own key, and press enter. **Do not put your key or this command in your report.** Anyone who reads your report would be able to use your key.

    
    ``` r
    census_api_key("PASTE_YOUR_KEY_HERE", install = TRUE)
    ```

  - VERY VERY IMPORTANT! COMPLETELY CLOSE DOWN R-STUDIO OR IT WON'T WORK    
  
  - Now, restart R-Studio and re-open your project. Reopen your Rmd lab report
  
  
::: {#boxblue}
**THIS WILL NOT WORK IF YOU DON'T COMPLETELY SHUT DOWN R-STUDIO AFTER RUNNING THE COMMAND**
:::  


<br><br>

### STEP 3: Download census data {.unnumbered}

We will use the American Community Survey (ACS). This is a survey that the US Census Bureau runs every year. We are using the "5-year" version, which combines the answers from 2020 to 2024 so that there are enough responses to report numbers for small areas.

Our areas are census tracts. A census tract is a small area designed by the Census Bureau for reporting statistics, typically containing a few thousand people.

<br>

- **[3A] Understand the variable list** <br> *Every census table has a code. To turn a count into a percentage, you need two numbers: the number of people (or households) in the group you care about, and the total number who were asked. The table below shows the eleven variables we will download.*

  - Read the table below, paying attention to who is being counted in each total.

  - Copy the table into your report under the 3A heading, so that you have it to refer to. To make this easy, expand the box under the table and copy/paste the text into the white (text) part of your report.

+-----------------------+--------------+--------------------------------------------------------+
| Our name              | Census code  | What it counts in each census tract                    |
+=======================+==============+========================================================+
| `total_pop`           | B01003_001   | Total population                                       |
+-----------------------+--------------+--------------------------------------------------------+
| `total_house`         | B25001_001   | Total housing units (houses, apartments etc.)          |
+-----------------------+--------------+--------------------------------------------------------+
| `income.total`        | B06010_001   | People aged 15+                                        |
+-----------------------+--------------+--------------------------------------------------------+
| `income.gt75`         | B06010_011   | ...who have an income of \$75,000 or more              |
+-----------------------+--------------+--------------------------------------------------------+
| `edu.total`           | B06009_001   | People aged 25+                                        |
+-----------------------+--------------+--------------------------------------------------------+
| `edu.bachelors`       | B06009_005   | ...whose highest degree is a bachelor's                |
+-----------------------+--------------+--------------------------------------------------------+
| `edu.graduate`        | B06009_006   | ...whose highest degree is above a bachelor's          |
+-----------------------+--------------+--------------------------------------------------------+
| `work.total`          | B08101_001   | Workers aged 16+                                       |
+-----------------------+--------------+--------------------------------------------------------+
| `work.home`           | B08101_049   | ...who work from home                                  |
+-----------------------+--------------+--------------------------------------------------------+
| `internet.total`      | B28002_001   | Households                                             |
+-----------------------+--------------+--------------------------------------------------------+
| `internet.broadband`  | B28002_004   | ...that have broadband internet                        |
+-----------------------+--------------+--------------------------------------------------------+

<details>

<summary>Expand for a version of the table that you can copy/paste into your report</summary>

<br>

```
| Our name           | Census code | What it counts in each census tract           |
|--------------------|-------------|-----------------------------------------------|
| total_pop          | B01003_001  | Total population                              |
| total_house        | B25001_001  | Total housing units (houses, apartments etc.) |
| income.total       | B06010_001  | People aged 15+                               |
| income.gt75        | B06010_011  | ...who have an income of $75,000 or more      |
| edu.total          | B06009_001  | People aged 25+                               |
| edu.bachelors      | B06009_005  | ...whose highest degree is a bachelor's       |
| edu.graduate       | B06009_006  | ...whose highest degree is above a bachelor's |
| work.total         | B08101_001  | Workers aged 16+                              |
| work.home          | B08101_049  | ...who work from home                         |
| internet.total     | B28002_001  | Households                                    |
| internet.broadband | B28002_004  | ...that have broadband internet               |
```

<br>

</details>

<br>

- **[3B] Download the data** <br> *The `get_acs()` command downloads census data. Here we ask for every census tract in one state, along with the tract borders (`geometry = TRUE`).*

  - Add a code chunk under the 3B heading and copy the code below into it. DO NOT RUN IT YET!

  - **The code will crash until you replace the two ANS with real values.**

    - `MyState` is the two-letter postal code for the state that contains Chicago, in quotes.

    - `MyProjection` is the EPSG code (a number, no quotes) of a map projection that suits Chicago. Chicago is in UTM zone 16 North. Go to <https://epsg.io> and search for "NAD83 UTM zone 16N" to find its 5-digit code.

  - Run the code. It will take a little time. `glimpse()` then shows you the columns that you downloaded.

    
    ``` r
    #----------------------------------------------------------------------
    # YOUR CHOICES. Replace each ANS, or the code will crash
    #----------------------------------------------------------------------
    MyState      <- "ANS"   # The two-letter code for your state
    MyProjection <- ANS     # The EPSG code for your map projection
    
    
    #----------------------------------------------------------------------
    # Download the census data for every tract in your state
    #----------------------------------------------------------------------
    State_Census.sf <- get_acs( survey = "acs5", year = 2024,
                                geography = "tract",
                                state     = MyState,
                                variables = c(
                                  total_pop          = "B01003_001",
                                  total_house        = "B25001_001",
                                  income.total       = "B06010_001",
                                  income.gt75        = "B06010_011",
                                  edu.total          = "B06009_001",
                                  edu.bachelors      = "B06009_005",
                                  edu.graduate       = "B06009_006",
                                  work.total         = "B08101_001",
                                  work.home          = "B08101_049",
                                  internet.total     = "B28002_001",
                                  internet.broadband = "B28002_004"),
                                geometry = TRUE,
                                output   = "wide")
    
    glimpse(State_Census.sf)
    ```

<br>

- **[3C] Understand estimates and margins of error** <br> *You will have seen that every variable now has TWO columns. `get_acs()` adds a letter to the end of each name: **E** is the Estimate (the Census Bureau's best guess of the value in that tract) and **M** is the Margin of error (how uncertain they are about that guess).*

  - Expand the box below and read about margins of error.

  - In your report, write down the estimated total number of housing units in *Census Tract 27; Macon County; Illinois*, AND the margin of error on that estimate.

  - Explain in a sentence or two what those two numbers mean together.

  - *Hint: click on `State_Census.sf` in your Environment tab to open it as a spreadsheet, then use the search box at the top right.*

<details>

<summary>What is a margin of error? Expand to read more</summary>

<br>

- The ACS is a survey. Only a sample of households in each tract are asked, so every number is an estimate.

- The margin of error tells you the likely range of the true value. The Census Bureau uses a 90% confidence level, so it is 90% confident that the true value is between (Estimate - Margin of error) and (Estimate + Margin of error).

- Example: an estimate of 1200 workers with a margin of error of 150 means the Census Bureau is 90% confident that the true number is between 1050 and 1350.

- Census tracts are small, so margins of error can be large compared with the estimate. This is one reason we remove tracts with very few people later in the lab.

- More detail here: <https://walker-data.com/tidycensus/articles/margins-of-error.html>

<br>

</details>

<br>

- **[3D] Tidy the data** <br> *To make life neater for this lab, we keep the Estimate columns only, give them simpler names, and overwrite the original data.*

  - Add a code chunk under the 3D heading, copy the code below into it and run it.

  - Check the `glimpse()` output. You should now have GEOID, NAME, eleven data columns and a geometry column.

    
    ``` r
    State_Census.sf <- dplyr::select(State_Census.sf,
                                     GEOID,
                                     NAME,
                                     total_pop          = total_popE,
                                     total_house        = total_houseE,
                                     income_total       = income.totalE,
                                     income_gt75        = income.gt75E,
                                     edu_total          = edu.totalE,
                                     edu_bachelors      = edu.bachelorsE,
                                     edu_graduate       = edu.graduateE,
                                     work_total         = work.totalE,
                                     work_home          = work.homeE,
                                     internet_total     = internet.totalE,
                                     internet_broadband = internet.broadbandE)
    
    glimpse(State_Census.sf)
    ```

<br><br>

### STEP 4: Download borders/domain {.unnumbered}

You now have data for every census tract in Illinois. We only want the tracts inside the City of Chicago, so we need the city's border. The `places()` command downloads the border of every city, town and village in a state.

*Finding the right border takes a little detective work: you run some code, look at the answer, then edit the code. So work through 4A, 4B and 4C in order. Each one has its own heading in your report.*

<br>

- **[4A] Search for your city by name**

  - Add a code chunk under the 4A heading, copy the code below into it and run it.

  - Look at the output. How many places in Illinois have "Chicago" in their name?

    
    ``` r
    #----------------------------------------------------------------------
    # Download the border for every town/city/village in your state
    # Filter the list to find every row that has "Chicago" in the NAME column
    #----------------------------------------------------------------------
    State_Places  <- places(state = MyState, cb = TRUE, year = 2024)
    CityBorder.sf <- dplyr::filter(State_Places, grepl("Chicago", NAME))
    
    #----------------------------------------------------------------------
    # Check how many rows you have. You want ONE.
    # If nrow = 0, it can't find your town (the search is case sensitive!)
    #----------------------------------------------------------------------
    nrow(CityBorder.sf)
    
    # and take a look at them
    CityBorder.sf
    ```

<br>

- **[4B] Choose the correct place using its GEOID** <br> *There is a problem! Several places contain the word Chicago (for example, Chicago Heights is a different town). Every place also has a unique ID number called a GEOID, so we can search for that instead.*

  - Look at the table printed by 4A. Find the row where NAME is exactly "Chicago" and write down its GEOID.

  - Add a code chunk under the 4B heading and copy the code below into it.

  - Replace ANS with the GEOID you found (keep the quotes), then run it.

    
    ``` r
    #----------------------------------------------------------------------
    # Search for the GEOID of the City of Chicago
    # THIS WILL NOT FIND ANYTHING UNTIL YOU REPLACE ANS WITH THE GEOID
    #----------------------------------------------------------------------
    CityBorder.sf <- dplyr::filter(State_Places, grepl("ANS", GEOID))
    ```

<br>

- **[4C] Check your border**

  - Add a code chunk under the 4C heading, copy the code below into it and run it.

  - Check that `nrow()` gives 1, and that the map shows the shape of Chicago, on the shore of Lake Michigan. If it doesn't, go back to 4B.

    
    ``` r
    #----------------------------------------------------------------------
    # Final check: should be one row only
    #    & make a map to check it's what you expect
    #----------------------------------------------------------------------
    nrow(CityBorder.sf)
    
    tmap_mode("view")
    qtm(CityBorder.sf, fill = "white", fill_alpha = 0.3, col = "blue", lwd = 2,
        basemaps = "OpenStreetMap")
    ```

------------------------------------------------------------------------

<br><br>

## PART C: DATA WRANGLING {.unnumbered}

### STEP 5: Geographic/variable selection {.unnumbered}

In this step you cut the Illinois data down to Chicago, then turn the census counts into densities and percentages.

<br>

- **[5A] Copy the code below into your report and get it working**

  - *R gives a warning about "attributes are constant" when it finds the centre points. It is safe to ignore.*

    
    ``` r
    #----------------------------------------------------------------------
    # Change the map projection to the one you chose in Step 3
    # and use st_make_valid to fix any broken shapes
    #----------------------------------------------------------------------
    State_Census.sf <- st_transform(State_Census.sf, MyProjection) %>% st_make_valid()
    CityBorder.sf   <- st_transform(CityBorder.sf,   MyProjection) %>% st_make_valid()
    
    
    #----------------------------------------------------------------------
    # Crop the state level census data to your city limits
    #   We keep a tract if its centre point is inside the city border.
    #   This keeps every tract WHOLE, so its population and percentages
    #   still match its shape.
    #----------------------------------------------------------------------
    # Find the centre point of every tract
    Tract_Centres   <- st_centroid(State_Census.sf)
    
    # Keep the centre points that are inside the city border
    Centres_In_City <- st_filter(Tract_Centres, CityBorder.sf)
    
    # Keep the tracts that match those centre points
    Census.sf       <- dplyr::filter(State_Census.sf, GEOID %in% Centres_In_City$GEOID)
    
    
    #----------------------------------------------------------------------
    # Find the area of each tract.
    # st_area gives square metres, so divide by 1,000,000 to get square km
    #----------------------------------------------------------------------
    Census.sf$AREA_km2 <- as.numeric(st_area(Census.sf))/1000000
    
    
    #----------------------------------------------------------------------
    # Work out densities and percentages
    # transmute makes new columns and ONLY keeps the columns you list
    #----------------------------------------------------------------------
    Census.sf <- transmute(Census.sf,
                           GEOID, NAME, AREA_km2,
                           total_pop,
                           total_house,
                           pop_density_km2        = total_pop / AREA_km2,
                           house_density_km2      = total_house / AREA_km2,
                           percent_income_gt75    = 100 * income_gt75 / income_total,
                           percent_BAdegree       = 100 * (edu_bachelors + edu_graduate) / edu_total,
                           percent_workhome       = 100 * work_home / work_total,
                           percent_housebroadband = 100 * internet_broadband / internet_total)
    
    glimpse(Census.sf)
    ```

<br>

- **[5B] Explain the code** <br> In your report, explain in your own words (at least 100 words) what each section of this code is doing and why. An excellent answer would include:

  - Why we changed the map projection before measuring areas.

  - How the code decides whether a tract is "in" Chicago.

  - How `percent_BAdegree` is calculated, and why it is divided by `edu_total` and not by `total_pop`.

<br><br>

### STEP 6: Account for missing data {.unnumbered}

Moran's I and LISA stop with an error if even one tract has a missing value. Missing values happen when:

- A tract has no people (parks, airports, the lake), because 0 / 0 has no answer.

- The census did not publish a number for that tract.

*This step comes AFTER the percentages are calculated, so that it also removes any tract where a percentage could not be worked out.*

<br>

- **[6A] Copy the code below into your report and get it working**

  - Look at the table that the code prints. It shows how many tracts touch 0, 1, 2, 3... other tracts.

    
    ``` r
    #----------------------------------------------------------------------
    # This code:
    #  Removes any "empty" tract
    #  Removes any tract with zero area
    #  Removes census tracts with very few people
    #     (Small totals mess up percentages, so I'm removing tracts with <30 people)
    #  Removes any tract containing ANY missing value
    #  (Re)-fixes any broken shapes
    #----------------------------------------------------------------------
    Census.sf <- Census.sf %>%
      dplyr::filter(!st_is_empty(geometry)) %>%
      dplyr::filter(AREA_km2 > 0) %>%
      dplyr::filter(total_pop >= 30)  %>%
      drop_na() %>%
      st_make_valid()
    
    
    #----------------------------------------------------------------------
    # Because we are going to use contiguity (touching) neighbours,
    # remove "islands": tracts that do not touch any other tract
    #----------------------------------------------------------------------
    # Count how many other tracts each tract touches
    Census.sf$n_touching <- lengths(st_touches(Census.sf))
    table(Census.sf$n_touching)
    
    # Keep the tracts that touch at least one other tract
    Census.sf <- dplyr::filter(Census.sf, n_touching > 0)
    
    
    #----------------------------------------------------------------------
    # Update the city border to match the tracts that are left
    #----------------------------------------------------------------------
    CityBorder.sf <- st_union(Census.sf)
    ```

<br>

- **[6B] Explain why islands matter** <br> In your report, explain why it's so important to remove islands, given the type of spatial weights matrix that you are about to make in Step 7.

  - *Hint: read Step 7 first. Think about what the "average of my neighbours" would be for a tract that has no neighbours.*

<br><br>

### STEP 7: Calculate spatial weights {.unnumbered}

As in Project 2, we need to decide which tracts count as neighbours (the neighbour matrix), then how much each neighbour counts (the weights matrix). ([Reminder here: Dr G's Autocorrelation tutorial](#T15_AutocorrelationCode))

<details>

<summary>Code for different types of neighbours and weights. Expand to read more</summary>

<br>

**Ways to choose neighbours.** Each of these makes a neighbour matrix. You only need one of them.


``` r
#----------------------------------------------------------------------
# QUEEN contiguity: tracts that share a border OR a corner
#----------------------------------------------------------------------
NeighbourMatrix <- st_contiguity(Census.sf, queen = TRUE)

#----------------------------------------------------------------------
# ROOK contiguity: tracts that share a border (corners do not count)
#----------------------------------------------------------------------
NeighbourMatrix <- st_contiguity(Census.sf, queen = FALSE)

#----------------------------------------------------------------------
# The next two measure the distance between the centre points of the
# tracts, so first find the centre points
#----------------------------------------------------------------------
Tract_Centres <- st_centroid(st_geometry(Census.sf))

# K NEAREST NEIGHBOURS: every tract gets exactly 6 neighbours, the 6 closest
NeighbourMatrix <- st_knn(Tract_Centres, k = 6)

# DISTANCE BAND: every tract whose centre is within 2 km.
# (The distance is in the units of your map projection.
#  That is metres for UTM, so 2000 = 2 km)
NeighbourMatrix <- st_dist_band(Tract_Centres, upper = 2000)
```

**Map the neighbours** to check that they look sensible. Each line joins two tracts that are neighbours.


``` r
plot(st_geometry(Census.sf), border = 'grey')
plot(NeighbourMatrix, st_geometry(Census.sf),
     col = 'black', lwd = 1, cex = .2, add = TRUE)
```

**Ways to choose weights.**


``` r
#----------------------------------------------------------------------
# style = "W": each tract's neighbours get an equal share, adding up to 1.
#              e.g. if a tract has 4 neighbours, each one has a weight of 1/4
# allow_zero = TRUE stops errors if a tract has no neighbours
#----------------------------------------------------------------------
WeightsMatrix <- st_weights(NeighbourMatrix, style = "W", allow_zero = TRUE)

#----------------------------------------------------------------------
# style = "B" (binary): every neighbour gets a weight of 1
#----------------------------------------------------------------------
WeightsMatrix <- st_weights(NeighbourMatrix, style = "B", allow_zero = TRUE)
```

<br>

</details>

<br>

- **[7A] Calculate the neighbour matrix.** Make a code chunk and calculate a 1st order ROOK spatial neighbour matrix for `Census.sf`. Save it as `NeighbourMatrix`.

<br>

- **[7B] Make a map of the neighbours** and check that the lines look sensible (e.g. no lines crossing the whole city).

<br>

- **[7C] Calculate the weights matrix.** Calculate a style = "W" weights matrix and save it as `WeightsMatrix`.

<br>

::: {#boxblue}
**CHECKPOINT**

Look at your Environment tab (scroll up past the functions). Before you carry on, you should have:

- `Census.sf` : your Chicago census tracts, with 789 rows and 13 columns.
- `NeighbourMatrix` : your rook neighbours.
- `WeightsMatrix` : your style "W" weights.
- `CityBorder.sf`, `State_Census.sf`, `State_Places`, `MyState` and `MyProjection` from the earlier steps.

If your `Census.sf` has a different number of rows, check that you ran Steps 5 and 6 once each, in order. If in doubt, click the "Run all chunks above" button and look again.
:::

------------------------------------------------------------------------

<br><br>

## PART D: MAPS/LISA/GETIS {.unnumbered}

### STEP 8: Initial maps {.unnumbered}

Before modelling anything, look at your response variable. *Remember that my examples use `percent_workhome`. Yours is `percent_income_gt75`.*

<br>

- **[8A] Make an initial map of your response variable**

  - Adjust my code below (or use your own map code from Project 2) to make a map of `percent_income_gt75`.

  - In your report, describe the pattern in two or three sentences, naming real parts of Chicago.

    
    ``` r
    # Make the map interactive
    tmap_mode("view")
    
    tm_shape(Census.sf) +
      tm_polygons(fill       = "percent_workhome",
                  fill_alpha = 0.6,
                  col        = NULL,
                  id         = "NAME",
                  fill.scale = tm_scale_intervals(style = "quantile",
                                                  values = "brewer.yl_gn_bu"),
                  fill.legend = tm_legend(title = "% of workers who work from home"))
    ```

<br>

- **[8B] Use Dr G's functions to make a LISA map and a Getis-Ord map** <br> *This is the new code that you loaded in Step 1B. Each function needs your data, the name of your column, a column of labels, your neighbour matrix and your weights matrix.*

  - Expand the box below to see how the functions work.

  - Make a LISA map AND a Getis-Ord Gi\* map of your response variable.

<details>

<summary>How to use lisa_map() and getisstar_map(). Expand to read more</summary>

<br>

**The code.** Here is my example for the percentage of people working from home. Each function draws a map and prints a table showing how many tracts are in each group.


``` r
#----------------------------------------------------------------------
# LISA map (Local Moran's I)
#----------------------------------------------------------------------
lisa_map(data        = Census.sf,
         variable    = "percent_workhome",
         label       = "NAME",
         neighbours  = NeighbourMatrix,
         weights     = WeightsMatrix,
         title       = "LISA: % of workers who work from home",
         data_source = "ACS 2020-2024")

#----------------------------------------------------------------------
# Getis-Ord Gi* map (hot spots and cold spots)
#----------------------------------------------------------------------
getisstar_map(data        = Census.sf,
              variable    = "percent_workhome",
              label       = "NAME",
              neighbours  = NeighbourMatrix,
              weights     = WeightsMatrix,
              title       = "Getis-Ord Gi*: % of workers who work from home",
              data_source = "ACS 2020-2024")
```

**Making the maps a good size.** These maps need space. Change the first line of your code chunk from `{r}` to `{r, fig.width=7, fig.height=6}`.

**Optional extras.** You can add any of these inside the brackets of either function:

- `mode = "view"` makes the map interactive.
- `basemap = TRUE` adds a background map.
- `colours = 2` (or 3, 4...) tries a different colour palette.
- `significance = 0.01` changes the p-value threshold (LISA only).

**What the two maps show.**

- **LISA (Local Moran's I)** compares each tract with its neighbours and sorts the tracts into groups. High-High and Low-Low are clusters of similar values. High-Low and Low-High are spatial outliers: tracts that are unlike their neighbours. Tracts where the pattern could easily have happened by chance are marked "Not significant".

- **Getis-Ord Gi\*** adds up the values in each tract and its neighbours, and asks if that total is unusually high (a hot spot) or unusually low (a cold spot) compared with the whole city. The colours show how confident we are (90%, 95%, 99%).

<br>

</details>

<br>

- **[8C] Describe the difference** <br> In your report, compare your LISA map with your Getis-Ord map. An excellent answer would include:

  - Where the two maps agree.

  - One thing that the LISA map shows that the Getis-Ord map cannot show (and why).

  - What both maps tell you about the spatial autocorrelation of your response variable.

------------------------------------------------------------------------

<br><br>

## PART E: REGRESSION {.unnumbered}

Now we bring in the predictor. *Reminder: I am predicting `percent_workhome` from `percent_housebroadband`. You are predicting `percent_income_gt75` from `percent_BAdegree`.*

<br>

### STEP 9: Relationships {.unnumbered}

- **[9A] Make an interactive scatterplot** <br> *The response variable always goes on the y-axis and the predictor on the x-axis. Do not add a line of best fit yet.* ([More examples here: Plots tutorial](https://psu-spatial.github.io/Geog364-2026/T6_plots.html))

  - Adjust my code below to make a scatterplot of YOUR response against YOUR predictor. Remember to change the axis labels.

  - Hover your mouse over the points to see which tract each one is.

  - In your report, describe the shape of the relationship. An excellent answer would include:

    - The direction (as one goes up, does the other go up or down?)
    - The form (a straight line? a curve? no pattern?)
    - The strength (are the points tightly packed or widely spread?)
    - Any unusual tracts, including their names.

    
    ``` r
    # Make the plot and save it
    MyScatter <- ggplot(Census.sf, aes(x = percent_housebroadband,
                                       y = percent_workhome,
                                       label = NAME)) +
      geom_point(alpha = 0.5) +
      labs(x = "% of households with broadband",
           y = "% of workers who work from home") +
      theme_classic()
    
    # Make it interactive
    ggplotly(MyScatter)
    ```

<br>

- **[9B] Discuss causality and prediction** <br> In your report, discuss whether we are looking at correlation or causation. An excellent answer would be around 150 words and use the ideas in the box below.

<details>

<summary>Things to think about for 9B. Expand to read more</summary>

<br>

*My example: tracts where more households have broadband also tend to have more people who work from home. Here is how I would think it through.*

- **Could the predictor cause the response?** Having broadband makes it possible to work from home.

- **Could it be the other way around?** People who start working from home might then pay for broadband.

- **Could something else cause both?** Office jobs are easier to do from home and also tend to pay more, which makes broadband affordable. In that case, the type of job is driving both of my variables.

- **Who is being counted?** My two percentages are measured on different groups (households for broadband, workers aged 16+ for working from home). Check the table in Step 3A for yours.

- **Tracts are not people (the ecological fallacy).** My data can tell me that *tracts* with more broadband have more home-workers. It cannot tell me that the *people* with broadband are the same people who work from home.

- **Prediction does not need causation.** A model can predict well even when the predictor is not the cause. Which of these are you claiming in the experiment overview?

<br>

</details>

<br><br>

### STEP 10: Simple Linear Regression {.unnumbered}

We are now going to fit a Simple Linear Regression (SLR) model: a straight line that predicts the response from one predictor. ([Background reading here: Dr G's SLR tutorial](https://psu-spatial.github.io/Stat462-2026/T11_SLR.html). *This link takes you to the website for my regression course.*)

<br>

- **[10A] Model summaries**

  - Expand the box below and adjust my code to fit YOUR model. Save it as `MyModel`.

  - Write out the equation of your model in your report, using the equation format and your own numbers.

  - Make a scatterplot that includes the line of best fit.

  - Print the olsrr model summary.

<details>

<summary>Dr G's code for 10A. Expand to read more</summary>

<br>

**Fit the model.** The `lm` command means "linear model". The formula is always written as `response ~ predictor`.


``` r
# Fit the model and save it
MyModel <- lm(percent_workhome ~ percent_housebroadband, data = Census.sf)

# Print the intercept and the slope
MyModel
```

**Write the equation.** R prints two numbers: the intercept (under `(Intercept)`) and the slope (under the name of your predictor). Copy the text below into the white (text) part of your report, then change the names and replace each ANS with your number.

```
$$\widehat{\text{PercentWorkHome}} = ANS + ANS \times \text{PercentBroadband}$$
```

*The hat over the response means "the model's prediction of".*

**Add the line of best fit to a scatterplot.**


``` r
ggplot(Census.sf, aes(x = percent_housebroadband, y = percent_workhome)) +
  geom_point(alpha = 0.5) +
  geom_smooth(method = "lm", se = FALSE, colour = "red") +
  labs(x = "% of households with broadband",
       y = "% of workers who work from home") +
  theme_classic()
```

**Print the model summary.**


``` r
ols_regress(MyModel)
```

<br>

</details>

<br>

- **[10B] Interpret the line of best fit** <br> Use the olsrr model summary from 10A. In your report, explain each of these in a sentence or two, in the context of income and education in Chicago:

  - **The "effect size" (slope), with units.** What is the slope, what are its units, and what does it mean in real life?

  - **Whether the relationship is 'significant'.** State H0 and H1, the p-value and your conclusion.

  - **R2.** What is it, and what does it tell you about your model?

<details>

<summary>How to read the olsrr model summary. Expand to read more</summary>

<br>

The summary has three tables.

- **Model Summary (top).** Find `R-Squared`. This is the proportion of the variation in the response that is explained by the model. Multiply by 100 to get a percentage. `RMSE` is the typical size of the model's mistakes, in the units of your response (percentage points).

- **Parameter Estimates (bottom).** The `Beta` column contains the intercept (first row) and the slope (second row).

  - *How I would write about my slope:* "For every extra percentage point of households with broadband, the percentage of workers who work from home goes up by [slope] percentage points, on average."

  - The `Sig` column is the p-value. For the slope, the test is H0: the slope is zero (the predictor tells us nothing about the response), against H1: the slope is not zero. A value printed as 0.000 means p < 0.001.

  - `lower` and `upper` give a 95% confidence interval for each number.

- **ANOVA (middle).** You do not need this table today.

<br>

</details>

<br>

- **[10C] Residuals and LINE** <br> *A residual is the mistake that the model makes for one census tract: residual = actual value - predicted value. A POSITIVE residual means the model's guess was too LOW. A NEGATIVE residual means the model's guess was too HIGH.*

  - **Look at the residual plots.** Expand the first box below and make the three residual plots for your model.

  - **Explain LINE.** In your report, write a sentence each on whether your model meets Linearity, Normality and Equal variance, saying which plot you used and what you saw.

  - **Look at the Moran's I/LISA of the residuals.** Expand the second box below. Add the residuals to your data, then make a residual map, a Moran scatterplot, a Moran's I test and a LISA map of the residuals.

  - **Explain Independence.** In your report:

    - Write out the Moran's I hypothesis test for your residuals (H0, H1, test statistic, p-value, conclusion).
    - Name one part of Chicago where your model's guesses are too low, and one where they are too high.
    - Explain whether your model meets the Independence assumption.

<details>

<summary>LINE and Dr G's code for the residual plots. Expand to read more</summary>

<br>

Linear regression makes four assumptions. If they are broken, we cannot trust the p-values and confidence intervals in the model summary.

+---------------------+---------------------------------------------------------+-------------------------------------------------------------+
| Assumption          | What it means                                           | How to check                                                |
+=====================+=========================================================+=============================================================+
| **L**inearity       | The relationship is a straight line, not a curve        | Residual vs fitted plot: no curve or bend in the points     |
+---------------------+---------------------------------------------------------+-------------------------------------------------------------+
| **I**ndependence    | The mistake in one tract tells you nothing about the    | None of the plots in this box can check this. For spatial   |
|                     | mistake in another tract                                | data we need a map. See the next box.                       |
+---------------------+---------------------------------------------------------+-------------------------------------------------------------+
| **N**ormality       | The residuals follow a bell-shaped curve                | QQ plot: points follow the line. Histogram: bell-shaped     |
+---------------------+---------------------------------------------------------+-------------------------------------------------------------+
| **E**qual variance  | The spread of the residuals is the same everywhere      | Residual vs fitted plot: an even band, not a fan or funnel  |
|                     | along the line                                          |                                                             |
+---------------------+---------------------------------------------------------+-------------------------------------------------------------+


``` r
# Residual vs fitted plot (Linearity and Equal variance)
ols_plot_resid_fit(MyModel)

# QQ plot (Normality)
ols_plot_resid_qq(MyModel)

# Histogram of the residuals (Normality)
ols_plot_resid_hist(MyModel)
```

*We are looking at these at a high level. Real data is never perfect. You are looking for obvious problems.*

<br>

</details>

<details>

<summary>Dr G's code for mapping and testing the residuals. Expand to read more</summary>

<br>

**Add the predictions and residuals to your data.** This makes two new columns in `Census.sf`.


``` r
Census.sf$Predicted <- predict(MyModel)
Census.sf$Residual  <- residuals(MyModel)
```

**Map the residuals.** Red tracts are where my model's guess was too low, and blue tracts are where it was too high. If the residuals were independent, the reds and blues would be scattered at random across the city.


``` r
tmap_mode("view")

tm_shape(Census.sf) +
  tm_polygons(fill       = "Residual",
              fill_alpha = 0.6,
              col        = NULL,
              id         = "NAME",
              fill.scale = tm_scale_continuous(values = "-brewer.rd_bu", midpoint = 0),
              fill.legend = tm_legend(title = "Residual (percentage points)"))
```

**Moran scatterplot and Moran's I test of the residuals.** This is the same test as Project 2, applied to the Residual column. I have chosen a two-sided test.


``` r
moran_scatterplot(data       = Census.sf,
                  variable   = "Residual",
                  label      = "NAME",
                  neighbours = NeighbourMatrix,
                  weights    = WeightsMatrix,
                  title      = "Residuals: work from home model")

global_moran_test(Census.sf$Residual,
                  NeighbourMatrix,
                  WeightsMatrix,
                  zero.policy = TRUE,
                  alternative = "two.sided")
```

**LISA map of the residuals.** Remember to make the code chunk a good size, e.g. `{r, fig.width=7, fig.height=6}`.


``` r
lisa_map(data        = Census.sf,
         variable    = "Residual",
         label       = "NAME",
         neighbours  = NeighbourMatrix,
         weights     = WeightsMatrix,
         title       = "LISA of residuals: work from home model",
         data_source = "ACS 2020-2024")
```

**How to read a LISA map of residuals.**

- **High-High:** a cluster of neighbouring tracts where the model's guesses were all too LOW.
- **Low-Low:** a cluster of neighbouring tracts where the model's guesses were all too HIGH.
- **High-Low and Low-High:** a tract where the model's mistake was in the opposite direction to its neighbours.

*If the model had explained everything that varies across the city, the mistakes would be scattered at random and almost every tract would be "Not significant".*

<br>

</details>

------------------------------------------------------------------------

<br><br>

## PART F: REFLECTION {.unnumbered}

Finally, reflect on what you found. Write your answers under the Reflection heading in your report.

- **Suggest what is missing.** Look at where your model's guesses are too low and too high. Suggest at least one additional variable that might improve the model, and explain why it would help in those specific parts of Chicago.

- **Think through what it means to break independence.** Your model summary in Step 10 included a p-value and a confidence interval for the slope. Based on your results in 10C, explain whether you trust them, and why.

<details>

<summary>A hint for the second question. Expand to read more</summary>

<br>

- When residuals are independent, every census tract gives the model a new piece of information.

- When neighbouring tracts have similar residuals, they are partly repeating each other. Your 789 tracts then contain less information than 789 independent observations would.

- What would that do to how confident the model *thinks* it is, compared with how confident it *should* be?

<br>

</details>

<br><br>

### **Congrats! Finished!** {.unnumbered}

## WHAT TO SUBMIT {.unnumbered}

<br>

### If you are using your own computer {.unnumbered}

 - Press knit one final time.
    You will have created two files; a `.Rmd` file containing your code and a `.html` file for viewing your finished document.

 - Find the html and RmD files in your Lab 6 folder on your computer.
    Double click the html file to open it in your browser and check it's the one you want to submit.

 - Check that your census API key is NOT in your report.

 - **You need to submit BOTH of these files on the relevant Canvas assignment page.**

<div class="figure">
<img src="./index_images/im_T1_WhattoSubmit.png" alt="Find them in your GEOG364 folder on your computer" width="100%" />
<p class="caption">(\#fig:L6-Submit)Find them in your GEOG364 folder on your computer</p>
</div>

<br>

### If you are using Posit Cloud online {.unnumbered}

 - Press knit one final time. You will have created two files; a `.Rmd` file containing your code and a `.html` file for viewing your finished document.

 - Go to the files tab and click on the little check-box by the RmD file.
    Then click the blue "more button" and press export.
    Save onto your computer.

 - Uncheck the .RmD box and click the box by the html file.
    Then click the blue "more button" and press export.
    Save onto your computer.

 - Check that your census API key is NOT in your report.

 - **You need to submit BOTH of these files on the relevant Canvas assignment page.**

<div class="figure">
<img src="./index_images/im_T1_CloudSubmit.png" alt="How do download the files from PositCloud" width="100%" />
<p class="caption">(\#fig:L6-CloudDownload)How do download the files from PositCloud</p>
</div>

<br><br>

## CHECK YOUR GRADE! {#CheckGradeL6 .unnumbered}

### RUBRIC {.unnumbered}

See canvas

