# Introduction

This wiki will provide some commentary on a number of the figures generated for the Scotland in Context manuscript. This material can be edited by anyone who wants to contribute, and it is hoped much of the material generated here will be used in the final manuscript. 

## Types of Lexis surface visualisation

There are broadly two types of Lexis surface visualisation used here
* **Shaded Contour Plots (SCPs)** : These use both shade/colour and contour lines to indicate variation in age specific log mortality rates over a Lexis surface, with the contour lines indicating positions across the Lexis surface over which the log mortality rates are broadly equal. I have moved increasingly from a divergent, monochromatic or dichromatic, colour scheme, in which darker shades of a colour indicate higher values and lighter shades indicate lower values; to a qualitative colour scheme, in which different distinct colours indicate different ranges of values. This is for a combination of aesthetic and interpretative reasons: i.e. the figures both look nicer and appear to be easier to understand when they are presented this way, although I might change my mind again...
* **Comparative Level Plots (CLPs)** : These are Lexis surfaces of differences between two Lexis surfaces, a 'specific' or 'index' surface, and a 'general' or 'reference' surface. An example of an index surface, to use diagnostic test nomenclature, would be the surface of age and year specific mortality rates in a particular country; an example of a reference surface would then be the surface of age and year specific mortality rates, over the same range of ages and years, for either a second country or broader region. A broader region, in this paper, is defined as an aggregation of population counts and death counts for specific age and year combinations from a number of different countries, such as those which define the United Kingdom, Western Europe, Europe, or 'the affluent world' (all available data within the Human Mortality Database, HMD). Within CLPs, red shades indicate that an age/year specific mortality rate in the index country is higher, i.e. worse, than the corresponding age/year specific value on the reference surface; conversely blue shades indicate lower, i.e. better, values compared with the reference surface. A contour line is added to some CLPS indicating where, along the surface, values 'cross over' from higher to lower or from lower to higher; i.e. at what ages, in which years, and for which cohorts, death rates in the index region change to being better or worse than in the reference region. Within some of the CLPs, thicker and more prominent contour lines are used to indicate areas within the surface with larger differences between index and reference regions' mortality rates. The shades correspond to differences in log mortality rates, using base 10. 

Additionally, some figures present lattices, showing the Lexis surfaces for a number of countries and regions within a single image, whereas other figures show just a pair of Lexis surfaces (males and females separately) for a single country, region, or comparison. The lattice figures show multiple surfaces using the same colour schemes and scales, making it easier to draw comparisons between the countries/regions included, whereas the simple paired images are each scaled according to the minimum and maximum values observed in that particular country/region. 


## Range of surfaces
Where possible, the Lexis surfaces cover the age range from newborns to 90 years of age, and the year range from 1900 to 2010. This inevitably means that some countries' records are missing for some years, or did not even exist for some of these years (for example, Northern Ireland). This will inevitably lead to some discontinuities over the year axis (the horizontal axis) for reference regions, as different countries are included in the aggregation for different years. However this becomes less of a problem when the number of countries being aggregated is larger. Visual inspection of the reference surfaces, revealed by looking at their SCPs for indications of discontinuity with year, also suggest this is not a substantively important issue. 


# Figures 

## SCP of Scotland 
![Scotland, SCP](https://github.com/JonMinton/Lexis_Surface_Difference_Maps/blob/master/figures/scotland_in_context/scotland_scp_iso.png)
X shows the shaded contour plot of male and female mortality rates from 1900 to 2010 within Scotland. 
The images are complex, contain a lot of information, and there is no single best way to start 'decoding' the figures. To begin, we suggest following the three contour lines labelled -1.0, corresponding to a 0.100 risk of dying in the next year, -2.0 (a 0.010 risk ) and -2.2 (approximately a 0.006 risk). If the risk of dying in the following year did not vary over time then each of these lines would be horizontal, but they are not. Instead each of these lines has been gradually moving upwards, i.e. to older ages, for more than 100 years, but in particular since around 1950. These reflect broad trends towards 'slower ageing', of facing adulthood mortality 'hurdles' at ever older chronological ages. For example, if we focus on the contour line marked -2.0 for females, we see that in 1920 this mortality risk was reached in the late forties; however, by 2000 this hurdle has shifted to the early sixties; for males the equivalent ages are the early forties in 1920, and the late fifties in 2000. By looking at the -0.1 contour line, a one-in-ten risk of dying in the next year, we see a similar trend in later years, with the risk faced in adulthood before the age of 80 years in 1920, but at (males) or after (females) the age of 80 years in 2000. 

Trends and patterns in childhood, from around the age of 3 to 17 years, and in early adulthood, from around the ages of 18 to 35 years, are dissimilar to those at older ages. Beginning with childhood, a 'wedge' of green regions within the Lexis surface, corresponding to mortality rate risks between around -3.0 and -4.0, emerges from the late 1940s onwards, within this age range. Looking at the contour lines within the range -3.0 to -4.0 for females, and from around -3.6 to -4.0 for males, a number of wedge-shaped 'chevrons' becomes apparent throughout childhood. 

Within the male Lexis surface, within age range from the late teens and early twenties, and from the early 1940s in particular, two tightly wound concentric circles appear. These of course correspond to elevated mortality risks due to the onset of World War 2. By looking at the contour oval marked -2.0 during these years, and also noting that there is another contour line labelled -2.0 at older ages, we can see that the effect of World War 2 was to raise the mortality risk for males in their early twenties to a level otherwise associated with males in their mid forties. A similar but much smaller age-specific period effect occurred for females too, but the additional mortality rate for young adults was not large enough to generate an additional contour line. (If more contour lines, spaced less far apart, were presented then concentric circles would appear in the female Lexis surface as well.) 


## CLP of Scotland vs UK

![CLP Scotland vs UK](https://github.com/JonMinton/Lexis_Surface_Difference_Maps/blob/master/figures/scotland_in_context/clp_scotland_against_UK.png)


Figure X shows the CLP of Scotland compared with the UK overall. As England & Wales represents around 85% of the UK population as a whole, the comparison is therefore largely against England & Wales. Darker cell shading indicates a greater deviation in risk parity, with each additionally darker shade indicating either an increased (red) or decreased (blue) risk of mortality in Scotland compared with the UK of up to around 25%. This means that the lightest red shades indicate mortality risk multiples in the range 1.00 to 1.25, and the next darkest red shades indicate mortality risk multiples in the region 1.26 to 1.58 (approximately 1.25 squared), and so on. Because of the relatively low numbers of deaths observed in childhood and early adulthood, together with Scotland's relatively small population size, substantial variation in age-specific death rates in Scotland can be expected between years within this age range, resulting in a fairly 'noisy' or speckled pattern within these areas of the Lexis surfaces.

Despite relatively few observations of deaths in particular single ages and years, a number of trends and patterns are still discernible. Perhaps the most obvious of these is the large patch of dark blue cells in the male Lexis surface during World War 1, suggesting that Scottish young Scottish males were much less likely to die of warfare during these years than equivalently aged males in England & Wales. (As Northern Ireland did not exist until after World War 1, the UK prior to 1922 was England & Wales, and Scotland.) There is some indication that young adult Scottish males, in their late teens and early twenties, were also slightly less exposed to the additional mortality risks associated with World War Two, in particular towards the end of the war, although also an indication that slightly older male Scots had a slightly elevated risk during these years, and that immediately following the war mortality risks in adulthood may have been slightly higher than in the rest of the UK. There is a patch of darker red cells associated with the mid to late 1940s, for Scottish females from late teenage years up to around the age of thirty as well, indicating that towards the end of and immediately following the Second World War, female mortality rates in this age group also fell behind that of the UK as a whole. 

In general, the Lexis surfaces for both males and females are a light salmon/pink colour, indicating a mortality risk at almost all ages in Scotland that was similar to but very slightly higher than that of the UK as a whole. This indicates that Scotland has tended to closely follow age-specific mortality trends in the UK, but also to always lag slightly behind that of the UK overall. However, there are a number of exceptions to this general picture. 

Turning first to the top left quadrants of the CLPs, there is some evidence that, historically, mortality rates amongst the elderly were slightly lower in Scotland compared with the UK overall, a pattern that persisted until the late 1920s. The patches of slightly blue cells in the male and female Lexis surfaces have a slightly triangular appearance, beginning from around the ages of 65 in the year 1900, and continuing to around 90 years old in around 1930. This pattern is suggestive of a very old protective cohort effect for Scots born in the 1840s. 

A more recent pattern is also apparent, beginning in the 1960s and affecting children and young adults: although the number of deaths in childhood are low and have been reducing steadily, meaning the data at these ages are particularly noisy, there is still a strong indication that, for the last two generations, mortality rates for male and females children and young adults in Scotland have been slightly lower than in the rest of the UK. This effect is stronger for females than for males, but apparent for both sexes.

Above childhood ages, however, darker shades of red become apparent for both males and and females, though more so for males, beginning in the late teens and early twenties, and from the late 1980s/early 1990s onwards. This slightly darker red shade corresponds to a relative age-specific mortality risk in Scotland in the within the range 1.58 to 2.51, indicating that age-specific mortality rates among young adults, and in particular young adult males, in Scotland have been around twice the equivalent rates in the UK as a whole. Like the blue patch in the top left quadrants of the Lexis surfaces, the patches of darker red shades have a slightly triangular appearance, hinting at a cohort effect, beginning in the late 1970s or early 1980s.  


## Lattice CLP of Each UK Country against UK overall

![UK Countries compared with UK overall](https://github.com/JonMinton/Lexis_Surface_Difference_Maps/blob/master/figures/scotland_in_context/clp_lattice_uk.png)

Figure XX shows CLPs for each of the UK countries in a single figure. Because the image already contains more than a single comparison between two regions, fewer breaks are used within the colour scheme of the level plots, with each difference in shade occurring at differences in 0.2, rather than 0.1, between corresponding log mortality values; this means that each shade indicates either an increase (red) or decrease (blue) in risk in the index country of around 58% compared with the UK as a whole. 

The most interesting comparison here may be Northern Ireland, which with a population even smaller than Scotland's (around one third the size), produces an even 'noisier' image. However a number of features are still apparent. Like Scotland, there is some evidence that historically mortality rates among the elderly were lower than in the UK as a whole, with some suggestion of a male protective cohort effect, perhaps associated with males born around 1900, and persisting into the early 1980s. Like Scotland, there is also evidence that males were less exposed to the excess mortality effects of the First World War than in the UK as a whole, suggesting that excess male mortality rates due to this conflict were predominantly borne by the English & Welsh. 

Despite Northern Ireland's small population, there is also clear evidence within the male CLP for Northern Ireland of excess mortality due to The Troubles, with clear patches of excess mortality associated with adults in the 20-40 year range, beginning in the early 1970s, abating slightly in the 1990s, but to some extent persisting to 2010. The darker vertical bands associated with 1971 and 1972 indicate these were particular bad years for young adult male mortality in Northern Ireland. The contrast between male and females in Northern Ireland since the 1970s is stark, with females born from this period experiencing, if anything, lower mortality rates than females of the same age in the UK as a whole. 

## SCP of Western Europe overall
![SCP Western Europe Overall](https://github.com/JonMinton/Lexis_Surface_Difference_Maps/blob/master/figures/scotland_in_context/we_overall_scp_iso.png)

Figure XX broadens the reference region, from the UK, to Western Europe. This means that the total population size is greatly increased, now including the populations of Austria, Belgium, Switzerland, Germany, France, Ireland, Luxembourg and the Netherlands as well as the UK nations. With larger numbers of observations, the 'noisiness' of contiguous cells is reduced, and genuine trends and patterns become easier to see. However, there are some caveats to highlight as well: The reference may be less representative, less comparable, than when a single other country or smaller group of countries is used. Additionally, not all countries' data are available for the entire period. In particular, data from Germany are only available after the Second World War, introducing a discontinuity to the data as this country's (or these countries') records become included. As Germany was only re-unified in the late 1980s, mortality trends in East Germany, especially, may be unrepresentative of trends and patterns within Western Europe more generally. [PERHAPS RE DO THIS WITH ONLY WEST GERMANY UNTIL REUNIFICATION]

Despite the above caveats, the SCPs show a number of long-term continuous patterns and trends in age-specific mortality rates in the region over time. As with the UK, following particular contour lines which cut through middle age and above can be a good place to start. In this case, we suggest following the contour lines labelled -1.8, -1.4, and -1.0, corresponding to risks of dying in the next year of 1.6%, 4%, and 10%, respectively. These contour lines have each been tending upwards since 1900, although the trends are somewhat more linear for females than for males. The differences between males and female exposure to additional mortality risks due to the two world wars, and the relative impact of the first compared with the second world war, are also apparent from this figure. 

Also apparent are the rapid reductions in the mortality risks of early adulthood for both males and females after the Second World War, trends that are perhaps most apparent by looking at the contour lines labelled -2.6, corresponding to around a 0.3% risk of dying in the next year. These contours rose rapidly to older ages for both sexes: in 1930 this contour intersected males aged around 17 years old, and by the year 2000 it had moved to the early forties; similarly for females the contour intersected with the age of 16 years old in 1930, and around 48 years old in 2000. The opening up of ever bluer shades on the level plots, corresponding to log mortality values below -3.4, and the corresponding chevron like appearance of contours associated with post-infancy childhood ages, from around the age of around three to around 17 years, since the late 1940s, shows clearly that childhood mortality rates in Western Europe are now at historically unprecedented low levels. As new contour 'chevrons' have continued to open up within this age range, there is also no reason to assume further reductions in childhood mortality will continue over the following decades.  

## CLP of Scotland Compared with Western Europe

![CLP Scotland vs Western Europe](https://github.com/JonMinton/Lexis_Surface_Difference_Maps/blob/master/figures/scotland_in_context/clp_scotland_against_western_europe.png)

Figure XXX compares mortality rates in Scotland with the broader Western Europe region profiled in the previous figure. This figure is similar to the comparison with the UK but not identical. For example, the appearance of two vertical bands shows that mortality rates for both genders towards both the start (1940) and the end (1944-1945) of the Second World War are lower in Scotland at almost all ages than in Western Europe, with age/gender specific mortality rates in these years around half that in Western Europe for young adults. There is slight evidence, however, of a small cohort effect for Scots born towards the end of the First World War, however, suggesting around a 50% increased risk for Scots from this cohort compared with Western Europe overall. This may be because Scotland had a much lower rate of exposure to the direct mortality effects of the First World War, as in other Western European countries it may have been that those afflicted with the 1918 influenza outbreak were less likely to have recovered, and so produced a cohort of affected but surviving children in the first place. There are also indications of additional detrimental cohort effects in Scotland beginning in the mid 1920s, and in 1939, possibly for similar reasons.

Following the Second World War, mortality rates in Scotland in childhood appear to have been similar to those in Western Europe overall, and in early adulthood to have been similar, but slightly lower, than in the reference region. However, following the 1980s this slight relative advantage compared in early adulthood appears to have disappeared, and instead become a relative disadvantage, especially for males, and in particular for males over thirty years old in the late 2000s. 

The main difference, however, between relative mortality risks in Scotland compared with Western Europe overall, has been a slight but persistent disadvantage from around the age of fifty years, a relative risk that appears to have been slightly greater for females than for males. 

## SCP of Different European Regions
![SCP of Different European Regions](https://github.com/JonMinton/Lexis_Surface_Difference_Maps/blob/master/figures/scotland_in_context/euro_regions_scp_lattice_spectral.png)

XXX shows SCPs for each of four mutually exclusive European regions, each comprising between three and 11 countries. Full definitions of the countries included in each of these regions is provided at the end of this document. The data for Eastern European countries do not go back as far as for some countries in other European regions.

Of the four European regions, Eastern Europe is perhaps the most distinct. Whereas the contours associated with mortality rates in older adulthood have trended upwards within Northern, Western and Southern Europe since the 1950s, contour lines over the equivalent sections of the Eastern European Lexis surfaces have tended to be relatively flat and horizontal for females in Eastern Europe, and to have declined slightly for males in Eastern Europe. For males in Eastern Europe, a number of these contours, in particular the -2.6 and -2.4 contour line associated with males in their twenties and thirties, dropped sharply in the late 1980s and early 1990s, whereas comparable contour lines in Western and Northern Europe, in particular the -2.8 contour line, appeared to move upwards at a slightly faster rate over the same years. For young adult Eastern European females similar but smaller effect is evident, in particular by following the contour labelled -3.2, associated with females in their early to mid twenties, however similar effects are not evident at older ages. 

All regions have shown very similar trends in reduced childhood mortality, with additional shades of blues and greens, and associated contour 'chevrons', opening up within the three to 18 years age range from the late 1940s onwards. For the three regions whose data series go back to 1900, there is evidence that childhood mortality rates had been continuing to reduce during the first half of the century, but accelerated in the second half of the Twentieth century. 


## CLP of Scotland compared with different European Regions
![CLP of Scotland against European Regions from 1900](https://github.com/JonMinton/Lexis_Surface_Difference_Maps/blob/master/figures/scotland_in_context/scotland_compared_with_euro_regions_clp_lattice_1900_2010.png)

XXX shows how mortality rate in Scotland compare with each of the European regions. Blues indicate lower mortality compared with the average within the region, and reds indicate higher mortality rates. Black contour lines separate positive and negative sections of the Lexis surfaces. 

Compared to Eastern Europe, mortality rates in Scotland are lower at all ages, and have been since the mid 1980s. This comaprative advantage appears to have been diriven by differences in cohorts, with the upwards diagonal shapes of the black contours suggesting that, cohorts born after around 1920 for males, and from around 1930 for females, have had lower mortality risks at all ages in Scotland than in Eastern Europe. For males, this relative advantage appears to have increased with each decade until the 1950s, and became strongest once these cohorts reached adulthood, and in particular around the age of thirty years. For females, the relative differences are less pronounced, but still present over broadly the same range of ages and years. 

Within all European regions, in fact, mortality rates within the age range 20 to 40 years appear to have been consistently lower for males in Scotland than elsewhere, with the exception of the a few years towards the end of the Second World War. For females, this relative advantage for younger adults disappeared in the late 1930s in females compared with aged matched females in Northern Europe and Western Europe. 

Compared to both Southern and Western Europe, mortality rates in Scotland tended to be lower during both world wars at all ages, and in particular compared to men of fighting age in the first world war. There is also a strong indication that, compared to Southern Europe in particular, and Western Europe to a lesser extent, childhood mortality rates in the first four years of life were also substantially lower in Scotland throughout much of the 1940s, and continuing into the late 1950s. 

For both males and females, any historical comparative advantage in mortality risks for younger adults (20 to 40 years) disappeared in the late 1980s and early 1990s. By the 2000s, this comparative mortality advantage for younger adults had been replaced by a comparative disadvantage, which has been worsening since the late 1990s. This loss of a comparative mortality advantage within this age group means that mortality rates in Scotland now tend to be higher than those of each of the European regions at all ages.

As the differences shown by the CLPS are differences in log values, and absolute mortality rates in childhood and early adult tend to be low throughout Europe, absolute differences in life expectancies between European countries are to a much greater extent determined by proportionate mortality rate differences at older adult ages. Here Scotland has been at a consistent disadvantage compared to each of the regions throughout almost all of the Twentieth century. Though, the comparison with the UK average also showed, there is some evidence of a cohort-driven comparative advantage for elderly adults up until the 1920s, and a brief period-effect driven comparative advantage compared to Southern Europe and Western Europe towards the end of the Second World War, in other years mortality rates for people from around the age of 40 onwards have always tended to be higher in Scotland than elsewhere in Europe. Compared to Southern Europe, which has experienced the most rapid reductions in age-specific mortality risks within Europe in recent decades, the comparative disadvantage for females within the age range 50 to 80 have been particularly pronounced since the early 1980s, as indicated by a large cloud of darker shading in this region of the female, Southern Europe Lexis surface. 


## CLP of Scotland compared with different European Regions from 1950 onwards
![CLP of Scotland against European Regions from 1950](https://github.com/JonMinton/Lexis_Surface_Difference_Maps/blob/master/figures/scotland_in_context/scotland_compared_with_euro_regions_clp_lattice_1950_2010.png)

XXX focuses on the period from 1950 onwards. With the exception of Eastern Europe, comparative mortality rates are now higher in Scotland at all ages except childhood, where the relatively small number of observed deaths make estimating underlying mortality rate trends difficult. Compared to males in Northern, Southern, and Western Europe, a relative advantage in mortality risks on early adulthood was lost in the late 1980s/early 1990s, with the black contour line, indicating where comparative advantage turns into comparative disadvantage, shifting downwards, to the start of adulthood and late childhood, during this period. For females a similar but slightly gentler trend is apparent compared to Southern and Western Europe, whereas results are more equivocal, but worse still, compared to Northern Europe, where it appears mortality rates may simply have been consistently higher at all ages since 1950. 


## Annual average differences in log age/sex specific mortality rates between other countries and Scotland from 1900
![Log differences over time](https://github.com/JonMinton/Lexis_Surface_Difference_Maps/blob/master/figures/scotland_in_context/log_differences_over_time.png)

An overall difference in a life expectancy results from the accumulated differences in mortality risks at all ages. Although the differences in annual mortality risks may be small at any single age, over the life course they can amount to substantial differences due to the way these small disadvantages and advantages accumulate. 

Figure XXX shows how, for each year from 1950 to 2010, the mean difference in age and sex specific log mortality rates in Scotland compares with 24 other countries in six different regions, including the rest of the UK as one region, and other Anglophone countries as another 'region'. This means that, unlike in the previous figures, the regions are not mutually exclusive. Differences above the zero line indicate that the average difference in log mortality rates is higher in Scotland than in the comparator country. 

Beginning with 'Rest of UK', the figure shows that on average log mortality rates have been higher in Scotland than England & Wales, and slowly rising since the 1970s. Compared with Northern Ireland, the average log mortality rate in Scotland has tended to be higher, except for much of the 1970s, where higher log mortality rates among younger adult males in Ireland led to a negative difference in average levels. 

Compared to other Anglophone nations outwith the UK, the average log mortality rate in Scotland has tended to be higher than in Ireland, Canada, and Australia, and becoming steadily worse. Average log rates tended to be lower than in Ireland until the 1970s, but have since been higher and rising. The only exception to this trend is the USA, now has a slightly higher average log mortality rate than Scotland, and has done so since most of the 1980s. 

Scotland's position compared to Southern European nations has also fallen , in particular since the late 1990s. Northern European nations have all tended to have lower average log mortality values, with the exception of Finland. Scotland's relative disadvantage has tended to be maintained compared with each of these nations, and in particular against Sweden. 

Compared to Western Europe, there is some evidence of both catch-up and fall-back in Scotland's average log mortality rate differences, with a period of catch-up lasting late in to the 1960s, then fall back from the lat 1980s onwards. Only compared to Eastern Europe, which also appears to be the most heterogeneous region in terms of differences between countries, does Scotland now compare favorably using this measure. 

This figure shows how, on average, log mortality rates for different ages and genders in Scotland have compared against log mortality rates at the same ages and genders in other countries, in the same year. It is effectively a summary of many vertical sections through a large number of CLPS compared with each of the 25 single countries being compared. However, as mortality rates are highest in infancy and in older adulthood, these are what matters most to overall difference in longevity. The following figure therefore shows differences in average mortality rates, rather than average log mortality rates.

## Annual average differences in age/sex specific mortality rates between other countries and Scotland from 1900, by year
![Differences over time](https://github.com/JonMinton/Lexis_Surface_Difference_Maps/blob/master/figures/scotland_in_context/differences_over_time.png)

Figure XXX, showing average differences in age and sex specific mortality rates, rather than log mortality rates as in figure XXX, is a clearer indication of how average relative advantages in Scotland compared with the comparator countries 'add up' to overall differences in longevity. Differences in infancy and mortality at older ages are therefore more important in determining the relative position of Scotland compared with these other countries in this plot. 

Beginning with the Rest of the UK, Scotland's position relative to Northern Ireland is now more consistently poor throughout the series, no longer dropping to a lower risk, on average, during the 1970s. As mentioned earlier, this is because the age groups in Northern Ireland who experienced higher mortality rates during this period compared with age-matched people in Scotland tended to be young adults, differences that were notable on the log scale but small on the identity scale. Compared with other Anglophone countries outwith the UK, Scotland's position is also shown to be worse, with consistently higher average mortality rates on the identity scale despite lower rates on the log scale. Again, this indicates that the comparative advantage Scotland has relative to the USA within some age groups tends to be within those age groups with low baseline mortality risk, and that these relative advantages among low risk groups are more than compensated for by higher mortality risks at older ages with higher baseline mortality risks. Average mortality rates were slightly lower in Scotland compared to Ireland for much of the 1980s and 1990s, but since the early 2000s have also been higher on average. 

There is evidence both that Scotland's position relative to Northern European nations has been persistently worse throughout the period, and also that the average mortality rates of countries in this region have converged sharply from 1950 onwards. A similar pattern of persistent relative disadvantage is apparent by looking at Western European regions, and there is also some evidence that average mortality rates have converged between many countries in this region, though with France and Switzerland consistently tending to have lower average mortality risks than other nations in the region. The average relative mortality rates in Spain and Italy are also now similar to those in France and Switzerland, whereas those in Portugal are closer to the slightly worse Western European average comprising the other Western European countries.  Only compared to Eastern European countries does Scotland's comparative average age/sex specific mortality rate look favourable, though within this region there is perhaps more heterogeneity than in any other region. 


# Appendix

## Appendix A : Definition of Regions 

* Western Europe:
 * Austria
 * Belgium
 * Switzerland
 * Germany 
 * France
 * Northern Ireland
 * Scotland  
 * England & Wales
 * Ireland
 * Luxembourg
 * Netherlands 

* Northern Europe
 * Denmark
 * Sweden
 * Finland
 * Norway
 * Iceland

* Southern Europe
 * Spain
 * Portugal
 * Italy

* Eastern Europe
 * Estonia
 * Lithuania
 * Latvia
 * Slovenia
 * Slovakia
 * Poland
 * Ukraine
 * Belarus
