# SrfAC

This is the README for the code used for Entropy and Jensen-Shannon distance anlysis in the paper
Stanisic et al., Mapping the nonribosomal specificity code through promiscuity-guided A-domain engineering. 
Chem. Sci. (2026) 17 (16): 8168–8181  https://doi.org/10.1039/d6sc00250a

The version used in the paper is released as v1.0.0

The code is a R markdown file, best read and executed in Rstudio. The following versions were used for development:
R version 4.1.2
Rstudio version 2022.07.1 Build 554

Lastly successful tested at_
R version 4.6.2
2026.11.0 Build 203

The code takes a give .csv file with the structure seen in ./Data as input.
The code is divided in cells that calculates the data frames and consecutive plots that can be seen in 
https://doi.org/10.1039/d6sc00250a

The only save output are svg files of the results. Additional output have to be made by the use by amending the code.

Libraries installed using above versions:
svglite
tidyverse
dplyr
ggplot2
reshape
forcats
RColorBrewer
Hmisc

For feedback or questions, please contact me on carl-magnus.svensson@leibniz-hki.de or cmgsvensson@gmail.com
