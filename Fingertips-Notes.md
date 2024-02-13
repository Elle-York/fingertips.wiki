Within the fingertipsR package we can connect to the Fingertips website (https://fingertips.phe.org.uk/) and do the following:

* create look ups
* extract data

**R Resources**

* The fingertipsR guidance document (package vignette) https://docs.ropensci.org/fingertipsR/

* An online paper which discusses the package in detail https://www.biorxiv.org/content/biorxiv/early/2017/09/15/189167.full.pdf

* An online guide to each function https://www.rdocumentation.org/packages/fingertipsR/versions/0.1.3

* Use in conjunction with PHEindicatormethods package https://cran.r-project.org/web/packages/PHEindicatormethods/index.html

* Online guidance from the Fingertips website https://fingertips.phe.org.uk/profile/guidance/supporting-information/api


**Functions in the fingertipsR package**

* fingertips_data - A data frame of data extracted from the Fingertips API
* fingertips_redred - Filters data returned by the fingertips_data function for values for areas that are trending statistically significantly worse and the spot value is significantly worse than the comparator (England or Parent) value in the latest year of that indicator
* select_indicators - Opens a browser window allowing the user to select indicators by their name, domain and profile using a point and click method.
* nearest_neighbours - Outputs a character vector of similar areas for given area. Currently returns similar areas for Clinical Commissioning Groups (old and new) based on NHS England’s similar CCG explorer tool or lower and upper tier local authorities based on CIPFAs Nearest Neighbours Model or upper tier local authorities based on Children’s services statistical neighbour bench-marking tool
* indicator_metadata - Outputs a data frame containing the metadata for selected indicators.
* area_types - Outputs a data frame of area type ids, their descriptions, and how they map to parent area types - e.g CCGs and STPs.
* category_types - Outputs a data frame of category type ids, their name (along with a short name) - as used in the pholio sheet.
* indicators_areatypes - Outputs a data frame of indicator ids and the area type ids that exist for that indicator
* indicators_unique - Outputs a data frame of indicators (their id and name only)
* indicators - Outputs a data frame of indicators within a profile or domain
* profiles - Outputs a data frame of live profile ids and names along with their domain names and ids
* indicator_order - Outputs a tibble of indicator ids and their sequence number for the provided domain and area type. This enables the user to order the indicators as they are ordered on the Fingertips website.
* fingertips_stats - Returns a sentence that summarises the number of indicators, unique indicators and profiles	
* deprivation_decile - This function uses the fingertips_data function to filter for the Index of multiple deprivation score for the year and area supplied, and returns the area code, along with the score and the deprivation decile, which is calculated using the ntile function from dplyr.

**Python with Fingertips**

* https://fingertips-py.readthedocs.io/en/latest/
* https://github.com/ukhsa-collaboration/PHDS_fingertips_py