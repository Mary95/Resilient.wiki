We'll discuss about the strategy we imagined to implement Resilient Service.

## File's Save
Say I am a regular user of SXP. Whenever I connect to SXP, all my files will be replicated (those which are created too !). To be able to trace those files, they must be marked with the peer sender ID. Each item will be replicated on 5 another connected  random peers. For example, two items can be replicated on totally different peers.  
At the moment, each item is visible on the network thanks to an advertisement. I have to create another advertisement per item dedicated to Resilient, to signal that this copy is retrievable for a backup. However, we don't know if the advertisement is sender dependent : have I to create it when I send my files or is it the receiver who have to do it?  
  

## File's Back up
If I lost my datas, when I connect to the network, we have two solutions :  
  
- I can hit a 'BackUp' button, and Resilient Service would scan network et retrieve all files marked with our user unique ID. But we need to modify the GUI to adapt this system.
- Each time I connect, Resilient Service would be activated automatically. It would scan the network all the time to retrieve files which are not present locally. But it's ressources-consuming and requires particular listeners to do so.  

Retrieving files requires to notice which published files'advertisements are resilient type and marked with my ID. Then I can request those files comparing their modification date and backup the most recent ones.  
  
## Strategy Weaknesses  
With this strategy, if peers are not connected to back up files, they're lost for an unknown amount of time.  
That's why we chose to replicate each file on different peers, to reduce the weaknesses of this technique.