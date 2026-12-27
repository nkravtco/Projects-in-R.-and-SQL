library(dplyr)      # for data management
library(readr)      # for data cleaning
library(ggplot2)    # for designing data visualizations

install.packages("dplyr")
install.packages("readr")
install.packages("ggplot2")

setwd("C:/Users/YourName/...")
getwd()

dataraw1 <- read.csv("FMP.csv")

#Since the data which I am using is actually a variety of different metrics, I decided to convert them into Z scores for the correlation test.
df_z <- dataraw1 %>%
  mutate(across(c(Designer,Gucci,Shoe.Hits,Bag.Hits), ~ as.numeric(scale(.))))

data1 <- df_z %>% select(-Date)

model1 <- lm(Gucci ~ Designer + Shoe.Hits + Bag.Hits, data = data1)  

summary(model1)

plot(model1)

long_z <- rbind(
  data.frame(period = data1$Period, measure = "Gucci",    z = data1$Gucci),
  data.frame(period = data1$Period, measure = "Designer", z = data1$Designer),
  data.frame(period = data1$Period, measure = "Shoe.Hits", z = data1$Shoe.Hits),
  data.frame(period = data1$Period, measure = "Bag.Hits", z = data1$Bag.Hits)
)

ggplot(long_z, aes(x = period, y = z, colour = measure)) +
  geom_hline(yintercept = 0, linetype = "dashed", colour = "grey50") +  
  geom_line(linewidth = 0.5) +
  labs(x = "2019                        2021                       2024", y = "Z-SCORE", colour = NULL,
       title = "          ATTENTION CHANGES 2019 - 2024") +
  theme("grey") +
  theme(legend.position = "top") +
  theme(base_family = "Helvetica") +
  theme(text = element_text(face = "bold"))

#Next the chi-squared test for the videos. 

dataraw2 <- read.csv("Video.csv")

perception <- chisq.test(dataraw2$PRE.1, dataraw2$POST, correct = FALSE)

print(perception)

summary(perception)

mean(dataraw2$PRE.1)

mean(dataraw2$POST)

sum1 <- sum(dataraw2$PRE.1)

n1 <- 49

prob1 <- sum1 / n1

sum2 <- sum(dataraw2$POST)

n2 <- 49

prob2 <- sum2 / n2

binom_prob_df1 <- data.frame(
  n_success = 0:n,
  prob = dbinom(0:n, size = n1, prob = prob2),
  group = "PERCEPTION AFTER"
)

binom_prob_df2 <- data.frame(
  n_success = 0:n,
  prob = dbinom(0:n, size = n2, prob = prob1),
  group = "BEFORE"
)

both_df <- rbind(binom_prob_df1, binom_prob_df2)
both_df %>%
  ggplot(aes(x = n_success, y = prob,colour = group)) +
  geom_line(linewidth = 0.5) +
  labs(
    x = "",
    y = "AVG. OF POSITIVE PERCEPTION",
    colour = NULL,
    title = paste0("PERCEPTION CHANGE VIA YOUTUBE, 2026")
  )+
  scale_colour_manual(values = c("#7CA318", "#A465DE"))+
  theme("grey") +
  theme(legend.position = "top") +
  theme(base_family = "Helvetica") +
  theme(text = element_text(face = "bold"))

#Next the difference in difference analysis to find out the effect of the price change.

didtrend <- read.csv("did_ready_trends.csv")

didwiki <- read.csv("did_ready_wikipedia.csv")

didtrend$did <- didtrend$gucci * didtrend$post

didwiki$did <- didwiki$gucci * didwiki$post

mydata <- didtrend

didreg1 = lm(index ~ gucci + post + did, data = mydata)
summary(didreg)

mydata2 <- didwiki

didreg2 = lm(index ~ gucci + post + did, data = mydata2)
summary(didreg)

geom_line(didreg2)

ggplot(fulldid, aes(x = week, y = index, colour = brand)) +
  geom_hline(yintercept = 0, linetype = "dashed", colour = "grey50") +  
  geom_vline(xintercept = 26, linetype = "dashed", colour = "grey50") +  
  geom_line(linewidth = 0.5) +
  labs(x = "03.16.2026                        07.13.2026                       11.2026", y = "ATTENTION (INDEXED)", colour = NULL,
       title = "          ATTENTION CHANGES 03 - 11 2026") +
  scale_colour_manual(values = c("#7CA318", "#A465DE"))+
  theme("grey") +
  theme(legend.position = "top") +
  theme(base_family = "Helvetica") +
  theme(text = element_text(face = "bold"))


