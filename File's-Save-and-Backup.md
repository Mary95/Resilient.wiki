We'll discuss about the strategy we imagined to implement Resilient Service.

## File's Save
Say I am a regular user of SXP. Whenever I connect to SXP, all my files which are not marked as "Saved", will be sent onto the network through an advertisement. To be able to trace those files, they must be marked with the peer sender ID. Each item will be replicated on 5 another connected  random peers. For example, two items can be replicated on totally different peers.  
  
when I create a new item, we have to do the same work.

## File's Back up
If I lost my datas, when I connect to the network, we have two solutions :  
  
- I can hit a 'BackUp' button, and Resilient Service would scan network et retrieve all files marked with our user unique ID. But we need to modify the GUI to adapt this system.
- Each time I connect, Resilient Service would be activated automatically. It would scan the network all the time to retrieve files which are not present locally. But it's ressources-consuming and requires particular listeners to do so.  
  
## Strategy Weaknesses  
With this strategy, if peers are not connected to back up files, they're lost for an unknown amount of time.  
That's why we chose to replicate each file on different peers, to reduce the weaknesses of this technique.