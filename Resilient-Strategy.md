We'll discuss here about the strategy we imagined to implement Resilient Service. Note that our approach is only theoretical and that the pseudo-code written here has to be adapted to the project's structure.

## Item's Save
Say I am a regular user of SXP. To make sure my items are safe, I need to replicate them on other connected peers when they're modified or when they're created. 


Whenever I connect to SXP, all my items will be replicated (those which are created too !). To be able to trace those items, they must be marked with the peer sender ID. Each item will be replicated on 5 another connected  random peers. For example, two items can be replicated on totally different peers.  
At the moment, each item is visible on the network thanks to an advertisement. I have to create another advertisement per item dedicated to Resilient, to signal that this copy is retrievable for a backup. However, we don't know if the advertisement is sender dependent : have I to create it when I send my items or is it the receiver who have to do it?  
  

## Item's Back up
If I lost my datas, when I connect to the network, we have two solutions :  
  
- I can hit a 'BackUp' button, and Resilient Service would scan network et retrieve all items marked with our user unique ID. But we need to modify the GUI to adapt this system.
- Each time I connect, Resilient Service would be activated automatically. It would scan the network all the time to retrieve items which are not present locally. But it's resources-consuming and requires particular listeners to do so.  

Retrieving items requires to notice which published items'advertisements are resilient type and marked with my ID. Then I can request those items comparing their modification date and backup the most recent ones.  
  
## From theory to practice  
As we decided lately to focus on theory because of practice issues, we built our reflection on the base that we were given : the 5 peers strategy. However, considering our approach is almost only theoretical and several complex interactions between all the modules, it might not work in practice. From that point, it could be interesting to research about wide-spread and recognized resilience strategy.