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
   
- I can hit a 'BackUp' button, and Resilient Service would scan network et retrieve all items marked with our user unique ID. But we need to modify the GUI to adapt this system.
- Each time I connect, Resilient Service would be activated automatically. It would scan the network all the time to retrieve items which are not present locally. But it's resources-consuming and requires particular listeners to do so.  
  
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
//persist, dès qu'on reçoit item, publier sur resilient
// supprime un item

Retrieving items requires to notice which published items'advertisements are resilient type and marked with my ID. Then I can request those items comparing their modification date and backup the most recent ones.  
  
## From theory to practice  
As we decided lately to focus on theory because of practice issues, we built our reflection on the base that we were given : the 5 peers strategy. However, considering our approach is almost only theoretical and several complex interactions between all the modules, it might not work in practice. From that point, it could be interesting to research about wide-spread and recognized resilience strategy.