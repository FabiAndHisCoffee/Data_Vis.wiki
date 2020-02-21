The short-version can be found here: [Enote.space](http://enote.space/project_team/summary.html)  

# Domain problem characterization:
The DFG is funded by the German government, one-third of the total funding
comes from the 16 states, the rest comes from the federal government. [Source](https://de.wikipedia.org/wiki/Deutsche_Forschungsgemeinschaft) 
Therefore the states have an even higher reason to secure their piece of the funding cake.  
-Wende?
For this reason, we decided to target people who have an interest in the fair distribution of funds to each state. This can be decision-makers in the state- or federal government, politician, professors and other receivers of research funds and last but not least the people living in each state (we included the people because this is the people that elected the local government and (hopefully) are also interested in the development of research facilities in their state).   
Common Questions are how much money each state provides the funding of research and how this compares to funding received. 
# Data /task abstraction:
For Data see this [Wiki-page](-----insert----).  
Unfortunately, there was no data on money received per project. Thatswhy we decided to count the number of projects which are funded per institution and state. This is the best measure for the size of funding we could come up with from the data and we think it represents well how funding differs from state to state.  
# Visual Encoding:
The question we wanted to tackle is highly related to geographical data. That leads to the conclusion that a map is the right visualization tool for us. We had multiple coloring iterations on the first map (the left one) because we got helpful feedback from our fellow student Nils Hutmacher. The next step was to create a visualization that works with time as an input and is intuitive for comparing. We scrolled some time through the D3 examples and stuck with the racing bar chart. The typical bar chart is used tons of times therefore the user is used to it and is more likely to be able to get the wanted message out of it. But the racing bar chart is adding a third dimension (in our case time) to it. The bars are changing depending on the values each year contains.
## Notes on styling
Afterward we planned our website layout. We wanted to have a clean looking website that contains just the needed information and does not distract the user from the shown visualizations. This leads to a slim looking website with basic text blocks and a bit more space for the graphs. The headline is just for navigation between our booth sides. The first site is the main page that includes graphs and explanations. The second is a short summary of the vision for the project. We decided to style the website with [Bootstrap](https://getbootstrap.com/) which is a simple Frontend-CSS-Framework.
# Algorithm design:
The data set we're relatively small, therefore we had no issues running the code efficiently.  