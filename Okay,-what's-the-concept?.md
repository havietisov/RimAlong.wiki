# Clarity  
The best generic explanation of concept you will find [here](https://www.gamasutra.com/view/feature/131503/1500_archers_on_a_288_network_.php).  
Below i will only explain only how things work in Rimworld and what is actually needed to make this work.

# What changes are made to RimWorld?  
Not as much as you might expect. First of all, calls of methods, that are very close to user input handling, are hooked up and mocked to do NOTHING, until their time comes, and, together with their respective arguments, stored into command pool until their time comes, while command pool being distributed between clients. Their times comes whenever it's time for all clients to execute command pool. Command pool is executed at the same tick number between all clients, so, results are actually the same. This is how AOE-3 approach works.