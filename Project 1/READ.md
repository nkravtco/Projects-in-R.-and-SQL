## _Impact of Luxury Pricing Changes on Brand Attention and Perception (Gucci, 2019–2026)_
**_Overview_**

An R statistical analysis assessing how pricing shifts between 2019 and 2026 influenced public attention and brand perception for Gucci.
The research sought to address two markers within the luxury climate:

* The discourse around the rise of prices for goods in the post-COVID period across the sector.
* Gucci’s struggle with falling sales across categories in the past year.

[Script in R](Projects-in-R.-and-SQL/.Project 1/.Code in R.)

---
**_Research Design & Hypothesis_**

Combining the two, the research was done to classify the merchandising decision to decrease prices as a signal (Ferragamo was used as a control group within the experiment):

* A positive audience perception, and an increase in attention is interpreted as a positive signal that the audience saw the change as a measure of reflexivity, and that the brand’s design equity remains strong.
* A negative audience perception, and low attention would be read as a signal that the decision marked defeat, where a lowering of prices as a last measure.

Hence, the research hypothesis was as follows: after the price cut, attention on Gucci will rise at the same rate or more than Ferragamo’s, while perception will be increasingly negative, citing the signal as significantly negative. 

---

**_Statistical Observations_**
* A preliminary analysis tested the trend of how attention on the brand changed between 2019 (reference price for consumers), 2021 and 2024 (years with price increases). 
  - The data showed a strong correlation which showed that attention peaked between 2019 and 2021, after which it fell in 2024.
 
      **Attention changes 2019-2024**

* The second part of the research analysed the perception and attention change after the price change in August of 2026.
  - The chi-squared test was used to compare the perception before and after the price change using coded YouTube commentary. A difference was observed between the two groups with the perception before having a higher peak.
  
     **Perception Before and After Price Cut**
    
* To analyze the attention, a difference-in-differences was used. This test yielded that there was no statistically significant change to attention after the pricing was lowered.

     **Attention Before and After Price Cut**
___

**_Research Result_**
* The hypothesis was proved wrong as the result was that while the perception of the brand became more negative after the cut, the attention on the brand did not change significantly. While the signal could be read as negative, it also marked a sense of disinterest in the brand, suggesting that the pricing decision would not make a significant difference in making the brand equity grow when assessing attention and perception. 

___

**_Data Sourcing & Statistical Analysis_**

* The Wayback Machine :
  - To source archived prices and confirm price changes for the items chosen for the study; the Ace Sneaker and the small Ophidia bucket bag. 
* Google Trends and Wikipedia APIs: 
  - For attention data. Brand pages, lookups of specific items, lookups of creative directors at the time. 
* YouTube comments:
  - Perception data, coded comments across official channel videos, influencer reviews and fashion commentary.
 
To protect API authentication credentials and respect rate limits, the raw ingestion script and raw data are omitted from this repository; the scripts here cover the complete downstream testing, transformation, and ggplot2 visualization pipeline in R.
