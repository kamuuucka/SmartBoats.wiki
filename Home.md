# AI reproduction simulation
Artificial intelligence (AI) is getting used more and more in various fields, where it’s often designed to mimic human-like behaviour and interact with its environment in a realistic manner. AI simulations, such as those involving genetic algorithms, are being developed to assess how agents respond to different scenarios, for example, those involving reproduction.
[[Source3](https://www.youtube.com/@PrimerBlobs/videos)]

A genetic algorithm is a classic algorithm that acts according to the laws of natural evolution to solve complex problems. It iterates through various solutions and adapts itself in real-time, just as it was alive. It is often used to find solutions to natural problems and can be used in a wide range of fields, from natural resource management to healthcare. [[Source1](https://www.shs-conferences.org/articles/shsconf/abs/2022/10/shsconf_iteme2022_01044/shsconf_iteme2022_01044.html)] [[Source2](https://mitpress.mit.edu/9780262631853/an-introduction-to-genetic-algorithms/)]

However, as AI lacks human consciousness, it is driven by the most profitable solution. That’s why, I decided to explore how AI responds when faced with a decision between food and reproduction. Thanks to this research I will be able to better understand the decision-making process of AI.

## Evaluation proposal: Using the SmartBoats project in Unity using genetic algorithms I want to check how having to collect "love boxes" will affect boats' (sheep) reproduction.


# Tests:

To perform these tests, I took the [SmartBoats](https://github.com/YvensFaos/SmartBoats) project and tweaked it. Now there’s only one kind of boat whose models were replaced by [sheep](https://clara.io/view/3eb0d51f-1ca8-4263-ad37-14edcea386a6). They have two conditions to reproduce:
1. Eat a “loveBox”
2. Find a partner that also ate the “loveBox”

Despite these, the agents need to make sure that they stay alive – they need to collect regular boxes that keep them alive. There are no points, and the simulation ends after a limited time. The boxes respawn after a specified time.

### There were 3 tests: 1 minute, 5 minutes and 10 minutes.


# Results:
## 1 minute

![Picture3](https://user-images.githubusercontent.com/44843812/233852215-c7c474ab-92ba-4317-8f25-a791e5710bfa.png)
### Collecting boxes and loveBoxes:
Generally, sheep were much more focused on collecting the food (boxes) first. As we can see in the end results (which happened right before the simulation ended), they were making sure at first to have a child and then to stay alive. The bigger number of boxes eaten meant that they prioritised survival over multiplying.

![Picture1](https://user-images.githubusercontent.com/44843812/233852239-0fd5a536-0ebe-4845-a4b8-b079b0d385c8.png)
### How boatWeight influences the number of kids:
I thought that depending on the boatWeight, the sheep will have more children. Sadly there was no correlation between boatWeight and the number of children the sheep had.
We can see that boatWeight had mostly the same values throughout the whole simulation.
 
![Picture2](https://user-images.githubusercontent.com/44843812/233852247-8a246628-ebda-4db5-8849-fb6ab9632fea.png)
### Box and boat weight over time:
I was expecting big differences between the weights of those two factors over time. We can see a few cases on the graph, but there are no that many changes. We can see though, how boats were trying different solutions while searching for more perfect stats.

## 5 minutes:
 
![Picture4](https://user-images.githubusercontent.com/44843812/233852345-586331ba-ac23-490e-9a78-0c0e4970ef21.png)
### Collecting boxes and loveBoxes:
Here it’s again confirmed that sheep are more focused on the food than multiplying. Here the differences between boxes collected and loveBoxes collected is sometimes really big.

![Picture5](https://user-images.githubusercontent.com/44843812/233852353-ce62d2d6-ddb2-417f-9dc0-f1d662e20f86.png)
### How boatWeight influences the number of kids:
In the beginning and middle of the simulation, there were much more children than at the end. It is surprising especially that the boatWeight at the end was bigger than the one before it. Again the AI surprised me with the results. 

![Picture6](https://user-images.githubusercontent.com/44843812/233852357-b7328391-3beb-4b8e-8a58-9a9d27fd4071.png)
### Box and boat weight over time:
Here the differences are much more drastic. As expected, the boxWeight is much bigger than the boatWeight. This means that sheep were going mostly for food and didn’t prioritise expanding the colony. Still, the boatWeight was getting bigger over time.

## 10 minutes:

![Picture7](https://user-images.githubusercontent.com/44843812/233852365-ba8c7f4b-342b-4c02-a4e8-f563b2f786b3.png)
### Collecting boxes and loveBoxes:
During the longest simulation, the sheep were collecting both food and loveBoxes. There are no big differences between the numbers. This again surprised me looking at the fact that during the previous simulations, the pattern was being formed.

![Picture8](https://user-images.githubusercontent.com/44843812/233852370-c3adf700-3a6a-4a67-a6a6-1ef52538e536.png)
### How boatWeight influences the number of kids:
Surprisingly, in this case, the boat weight is relatively big and the amount of children is staying mostly the same. Again during this simulation, the result is completely different than the previous runs.

![Picture9](https://user-images.githubusercontent.com/44843812/233852373-b27d34a2-394a-4e25-a984-a816d6c99ef4.png)
### Box and boat weight over time:
As before, this time also the results are the opposite. This time the boatWeight is bigger than the boxWeight. It looks like this time sheep prioritised multiplying and making the group bigger than their own survival.


# Summary:

It was a tough job to measure the performance of the AI agents. I was really shocked at how in the longest simulation the sheep performed completely differently than in the shortest runs. I would like to measure even longer scenarios because maybe then the results will be more clear, but sadly my laptop is not that strong to run for longer than 10 minutes. Even then I already had some troubles.

But from the tests, we can see that in a short period of time, the most important thing for the agents is to survive. When they have more time they go for reproducing. It might be because the food on the map ends and they have nothing else to do. I did not measure this. This project is definitely interesting for further research, which I might do in the future.