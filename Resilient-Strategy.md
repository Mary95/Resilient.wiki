We'll discuss here about the strategy we imagined to implement Resilient Service. Note that our approach is only theoretical and that the pseudo-code written here has to be adapted to the project's structure.

## Item's Save
Say I am a regular user of SXP. To make sure my items are safe, I need to replicate them on other connected peers when they're modified or when they're created. To be able to trace them back, they have to bring an information which identify them as my property. That's why, we will attach our PeerID. Note that each item will be replicated on 5 random peers. The peers can be different from an item to another :  
  
    method save_item(Item i, int peerID){ //called for each item
        PeerList peers = find_random_peers("connected"); //select 5 random peers  who published "connected" Advertisement.
        for(each peer in PeerList){
            send_item(i, peerID);//send item marked with PeerID in a Resilient Item Service.
        }
    }   

## Item's Back up
If I lost my datas, when I connect to the network, we have two solutions :  
   
- We can hit a 'BackUp' button, and Resilient Service would scan network et retrieve all items marked with our user unique ID. But we need to modify the GUI to adapt this system.
- Every time we connect, Resilient Service would be activated automatically. It would scan the network all the time to retrieve items which are not present locally. But it's resources-consuming and requires particular listeners to do so.  
  
When backup sequence is activated :  
  
    method search_item_on_network(int peerID){  
        ItemList items; //create a list of items available for backup
        //add all items marked with peerID
        return ItemList items;
    }  
  
Then we have to check if items are up to date or not :  
  
    method retrieve_item(ItemList backup_items){ //called for each item available
        for(each item i in backup_items){
            if(is_most_recent(i)){// cheach if item is existing and/or up to date
                add_item(i); //adding item to our user profile
            }  
        }  
    }  

    method is_most_recent(Item item){  //check if item exists in local storage and if so, check if update is most recent or not
        if(is_in_local(item)){
            if(item has more recent updating date){
                suppress_item(old_item);
                add_item(item);
            }
        }  
        else{
            add_item(item);
        }
    }  

If we want to make a saved item available for a backup, we have to show it on the network. When an item a received by a peer host, a persistence method could publish an advertisement on the network :  
  
Then we have to check if items are up to date or not :  
  
    method persist(){ //called for each item received event
         if(a new item is received){ //When a listener detect such an event
             publish(new Advertisement("item available", item.peerID)); //Item available for back up is published with original owner peer ID. 
         }
    }   
Note that when an host peer disconnect, all backup advertisements has to be destroyed. Therefore, when reconnecting, host peers has to publish all backup items advertisement again.  

##Item suppressing problem  
What if a backup item that we host has already been suppressed? To simplify many interactions about suppressing or modifying mechanics, it could be good to implement a kind of a validity period attached with a backup file.  
When we send backup files to other peers, a timer start on the sender side. Every time the standard amount of time for a backup file runs out, we save a refreshed copy on other peers with the standard save_item method. On our backup files host's side, when the validity period is reached, the backup file is deleted and the advertisement destroyed. Due to the fact that we use standard procedure to replicate items regularly, it increases the spreading of our backups on the network.  
The time of the validity period attached to a backup file should elapse when the sender and the host are both connected at the same time. If the host is not connected, we can't interact with the backup file. If the sender isn't connected, it makes no sense to erase the file since no changes have been made on the sender's side. 
  
When we suppress a given item :  
    - If some host peers of our backups are connected, we can send a suppress request marked with the item ID. We would send this request to the right hosts because we could use the ID of the backup Advertisement publisher. On the hosts'side, when this event is detected, the backup file is erased and the advertisement is destroyed.  
    - If they're not connected, next time they reconnect at the same time as the sender, remaining validity period will continue to elapse. It will remain available for backup for the rest of the validity period then erased if no backup is requested.  

There are still some problems with this technique. For example, I have suppressed an item today and one of my backup host hasn't connected for a long time. When he will reconnect, he will publish an advertisement of my suppressed item : his backup file is deprecated. We thought about different options but we haven't found a viable option that doesn't modify the already existing structure of SXP.  

##Item modifying problem  
When I need to modify an item, the timer of backup sending has to be reset. Then we use the standard procedure to suppress an item and afterwards the one to save an item on the 5 peers which are now hosting an old version of my item (we have to find their ID first ! Like in suppressing mechanic).  
  
As it shares the same pattern as the suppressing mechanic it also shares the same weaknesses. For example, if I modified an item yesterday and one of my backup host hasn't reconnected for 3 weeks, if I ask for a backup, I can retrieve a deprecated version if it's the only one available.

## From theory to practice  
As we decided lately to focus on theory because of practice issues, we built our reflection on the base that we were given : the 5 peers strategy. However, considering our approach is almost only theoretical and several complex interactions between all the modules, it might not work in practice. From that point, it could be interesting to research about wide-spread and recognized resilience strategy.