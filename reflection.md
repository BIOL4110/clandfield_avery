# BIOL*4110 Self-Reflection

**Word Count: 1,491**

## 1. Where you started and where you are now

  At the beginning of the semester, I had some prior experience working with R through other 
courses (e.g., STAT*2230); however, I was mostly dependent on code provided by instructors. Even 
though I was able to follow along with the code provided and make some minor adjustments, I was 
not very confident writing code from scratch by myself. Throughout this semester, I have gained
a much better understanding of what each function does and how they can be applied to different 
datasets and research questions.

  One of the most valuable skills I developed throughout this course was learning how to create and 
customize figures using the ggplot2 package. For example, during an in-class activity using the Gapminder 
dataset,we explored how different types of figures could be used to visualize trends in life expectancy across 
continents. We used functions such as group_by() and summarize() to calculate average life expectancy before
visualizing temporal trends using geom_line().

```r
gapminder |> 
  group_by(continent, year) |> 
  summarize(lifeExp = mean(lifeExp)) |> 
  ggplot(aes(x = year, y = lifeExp, colour = continent))+
  geom_line()
```

  This activity helped me develop a better understanding of how individual functions could be combined and how 
different types of figures could be used to effectively communicate patterns within a dataset. I was later able
to build upon these skills when producing more complex figures for our final group project.

  Other valuable skills I gained throughout this course were learning how to construct statistical models and visualize
their results. This was especially useful during our final group project, where we investigated how invasive plant presence, 
forest decline, and coarse woody debris were associated with native tree seedling abundance in Ontario forests. My main 
responsibilities were deciding which models to use and then constructing generalized linear mixed-effects models using the 
glmmTMB package and visualizing the relationships between environmental predictors and native tree seedling abundance using 
the visreg and ggplot2 packages.

Examples of this skill are demonstrated in the following code from our group's 04_models script:

```r
glmm_invs_plot <- glmmTMB(
  NativeSeedlings ~ invs_in_plot + Year + (1 | Plot),
  data = OFBN_dataclean,
  family = Gamma(link = "log"))
```
```r
invs_vis <- visreg(glmm_invs_plot, "invs_in_plot", scale = "response", plot = FALSE, predict = list(re.form = NA))
```

Before this course, I would have had to rely heavily on provided code to construct this model and figure. However, I now 
have a better understanding of how to specify response variables, predictors, fixed and random effects, and statistical 
distributions based on the characteristics of a dataset.

## 2. Building confidence

One of the biggest changes I noticed throughout this semester is my confidence in working with R. In the past, I felt 
discouraged whenever I received an error message, especially when I did not understand its cause. My dependence on provided 
code made me a lot less confident in resolving problems independently. Although I still encounter difficulties when coding, 
I have become more comfortable working through errors and recognizing them as a normal part of the learning process, even for 
experienced programmers.

I found Joey's live coding sessions particularly helpful in developing my confidence. Having her explain each step helped me
understand what the code was doing and why certain functions were being used. The “Your Turn” exercises reinforced my understanding
by allowing me to apply these skills independently. For example, during an in-class activity using the Palmer Penguins dataset,
I learned how to manipulate categorical variables using fct_reorder() to organize boxplots by island in descending order of median 
body mass rather than alphabetical order. 

```r
penguins |> 
  filter(!is.na(body_mass_g)) |> 
  mutate(island = fct_reorder(island, body_mass_g, .fun = median, .desc = TRUE)) |> 
  ggplot(aes(x = island, y = body_mass_g))+
  geom_boxplot()
```

This activity helped me recognize how data manipulation and figure organization can improve the communication of ecological patterns.
I was able to build upon these visualization skills by incorporating observed data, model predictions, and confidence intervals into 
figures for our final group project. Successfully applying these skills independently demonstrated how much my understanding of R and 
confidence in my coding abilities had developed.

  Another experience that contributed to my confidence was completing my portion of our final group project. One challenge was determining
which statistical model was most appropriate for our data. I initially struggled to understand how to account for temporal variation by 
including year as a fixed effect and repeated sampling of forest plots by including plot as a random intercept. Additionally, I had to 
understand why a Gamma distribution with a log link was ideal for our positive, right-skewed response variable. This was particularly 
challenging because it required me to understand the statistical reasoning behind the code rather than simply getting the code to run.

  I also encountered difficulties generating model predictions and confidence intervals using visreg and incorporating them into figures 
using ggplot2. Successfully producing figures that communicated our statistical results was particularly rewarding, as it demonstrated
my ability to combine multiple R packages.

The teaching assistants were also particularly helpful throughout our group project. Being able to ask questions about coding and statistical
analysis helped me better understand our analytical decisions. I learned that asking for assistance was an opportunity to develop a deeper
understanding rather than simply obtain a solution. I now feel much more confident in my ability to work independently with code and ecological 
data. Although working with unfamiliar packages and selecting appropriate statistical models can still feel intimidating, I am more comfortable 
finding resources, asking questions, and working through these challenges.

## 3. A time you got stuck

  One of the most frustrating and perplexing challenges I encountered during our final group project was having code run successfully on my computer
but run into errors on my group members' computers. This was particularly frustrating because the code appeared to be working properly on my 
computer, making it very difficult to determine why others were experiencing problems. It also made collaborating on our project more challenging,
since we needed to make sure that every group member could access and run the same scripts.

  The issue appeared to be related to differences in the versions of R packages installed on our computers. This made troubleshooting particularly 
challenging because the same code produced different outcomes depending on who was running it. This experience helped me recognize that successfully 
running code on my own computer does not necessarily mean that it is reproducible. It also demonstrated the importance of maintaining consistent 
package versions and documenting the packages required to run shared scripts. To troubleshoot this issue, I compared my code and installed packages 
with those of my group members. With the help of the teaching assistants, we were able to identify potential causes of these inconsistencies and fix them.

  Going forward, I would like to try and test my scripts in a clean R session and ensure that all necessary packages, datasets, and objects are explicitly
loaded or created within the scripts. When encountering a similar problem, I would first compare the computing environments and identify whether the issue
is related to the code itself or differences between computers before making unnecessary changes to the code.

## 4. Thinking like an ecological data scientist

  One concept from this course that changed how I think about ecological data was the importance of reproducibility and critically evaluating statistical analyses.
Before this course, I was mainly focused on successfully running statistical analyses and obtaining results. However, through our final group project, I developed
a greater appreciation for the importance of documenting analytical decisions, selecting appropriate statistical models, and checking model assumptions.

  When constructing the GLMMs for our group project, I had to consider the distribution of the response variable and how repeated sampling of forest plots could 
influence our analysis. I also learned how to compare candidate models using AIC and assess model assumptions using diagnostic plots. These steps helped me 
recognize that successfully running a statistical model does not necessarily mean that the model is appropriate for the data.

  For example, if we had not accounted for repeated sampling of forest plots, observations collected from the same plot in different years could have been incorrectly
treated as independent. This could have influenced the estimated uncertainty of our results and potentially caused us to come to misleading ecological conclusions.

  Reproducible scripts are particularly important in ecological research because researchers often work with complex datasets collected across multiple locations 
and time periods. Documenting each step of an analysis allows other researchers to understand, evaluate, and reproduce the decisions that were made. Through this
course, I have developed a greater appreciation for the importance of the entire analytical process rather than only focusing on the final results.

## 5. Looking ahead

  As a Wildlife Biology and Conservation student, I believe the skills I developed throughout this course will be valuable in future courses and potential opportunities 
involving ecological research. For example, I would be interested in applying these skills to wildlife monitoring data to investigate how environmental conditions 
influence wildlife abundance or habitat use. This would involve organizing ecological data, constructing statistical models, and visualizing relationships between variables.

  Moving forward, I would like to become more familiar with additional R packages that could be useful for wildlife and conservation research. By the end of March 2027,
I would like to work through an introductory tutorial for the unmarked package, using one of its example wildlife-monitoring datasets, to better understand how species
occupancy can be estimated while accounting for imperfect detection.

  I believe continuing to practice writing code independently and applying my existing knowledge to unfamiliar datasets and R packages will help me maintain and further 
develop the confidence I gained throughout this semester.




There was no use of generative AI in the writing of this reflection
