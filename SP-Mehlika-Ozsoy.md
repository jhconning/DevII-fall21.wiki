In this project I aim to show the existence of wage inequality between regions (and industries) due to industrial agglomeration.


There are some papers focusing on the agglomeration and income (wage or GDP) inequality relation. To make my case clear, I have to mention some of them. Most of them define agglomeration as 'urbanization' i.e. number of workers working in urban sector. In "Agglomeration, Inequality and Economic Growth" by [ David Castells and Vicente Royuela (2011)](https://ideas.repec.org/p/ira/wpaper/201114.html) the sequence of events occur as follows: due to higher returns and lower transportation costs, firms and workers tend to cluster in big cities. Labor mobility makes it easy for workers to concentrate. This concentration, so called agglomeration brings higher wages in urban sector and this urbanization is related to inequality in early stages of development i.e. in the short run or the medium run.


[Karen H. Midelfart (2004)](https://www.etsg.org/ETSG2004/Papers/midelfart.pdf) asks the question "Does agglomeration explain regional income inequalities?" and shows that the power of agglomeration to explain wage differences among regions is higher than the education (skill) levels of workers. She uses 1989 and 1999 Norway data including NUTS 3 and 4 region codes to determine regions; GDP per hour worked by employees and average hourly earnings as income measures; four education categories and number of population in that categories to measure skill. To measure agglomeration she uses two different scales: manufacturing density as the ratio of number of people working in manufacturing sector in a region to the total land are of the region (squared kilometers). The other one is the employment density as the ratio of number of total employment in a region to land area. The main problem of the paper as she also indicates (and probably will be my main problem if I do not build a theoretical model) is endogeneity in the regression setting. While concluding that agglomeration creates income differences, the other case is also valid: high productivity/income may attract workers to the region which creates a clustering. She uses the population density of the regions in 1951 as a instrumental variable to cope with the issue. By doing so, she separates the incentives of people who decided to live in that region before the year that she is interested to measure agglomeration.


The last paper I come across based on the subject is "Agglomeration and Firm Wage Inequality: Evidence from China" in which [Chen et al (2017)](https://ideas.repec.org/p/pra/mprapa/83516.html) builds a NGEM to show the wage dispersion in China cities using the estimation below:


WageDis<sub>i,t</sub> = β<sub>1</sub>CitySize<sub>i,t</sub> + γ<sub>1</sub>Control<sub>i,t</sub> + α<sub>i</sub> + δ<sub>t</sub> + ε<sub>i,t</sub> 


where WageDis is the cross-firm wage dispersion within city measured as the standard deviation of log wage across manufacturing firms in city i in year t, CitySize is the log population. α<sub>i</sub>  and δ<sub>t</sub>  are city and time (year) fixed effects.
 
 Following this literature, I want to build a relation between wage dispersion in region r and year t with industry i and industrial agglomeration. Hence, I do not want to focus on only one industry and prefer to include them all. I want to be able to see if there is a meaningful result and a connection if wages are more equally/unequally distributed when a sector is agglomerated in a region, specifically. I want to compare within region, across regions and across industries. My data is firm-level panel data which consists information of employment, wage, sales, sector (NAICS 4 digit), region (NUTS 3). Hence estimation of the simplest form can be shown as follows:

WageDis<sub>i,r,t</sub> = β<sub>0</sub> + β<sub>1</sub>AggIndex<sub>i,r,t</sub> + β<sub>2</sub>Control<sub>i,r,t</sub> + Fixed Effects + ε<sub>i,r,t</sub> 

where WageDis is the standard deviation of logarithmic wage across all firms in region r and year t, with sector i. Fixed Effects can be built for region, industry and year. AggIndex is an index to measure industrial agglomeration. I thought about using the EG Index [Ellison-Glaeser 1994](https://www.nber.org/papers/w4840), however it only allows for industrial level agglomeration in all nation. I may use it while comparing the agglomeration of a specific sector in all nation, yet it is not useful to see industrial differences within a region. For this I may need to build a new one simply as the share of industrial employment in a region.


 Using my current firm level panel data ([AMADEUS](https://amadeus.bvdinfo.com/version-2019919/home.serv?product=AmadeusNeo)), I may simply do the estimation however it has many flaws without a GEM. For control variables I am in process to build some ideas. To handle endogeneity I plan to use IV estimation.


 Instead of using wage dispersion, I may also look at regional GDP differences and average hourly earnings (based on industry) if I have the data.

This is a very informal description of my project. I am still looking for similar papers to avoid an overlapping situation. I hope you can all give me feedback and share your thoughts.
