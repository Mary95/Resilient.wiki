As we encountered several difficulties during development, our work remain mostly theoretical.
  
Note = All code snippets below is only EXAMPLES to indicate project's places where we believe you should focus your efforts : methods to overload/implement...
 
## 1. Creation of the unique ID
When a user is created, we associate with it an user ID in User.java. This ID is passed to PeerFactory as the peer ID. Since we can't modify the ID of the user in database, we can only modify the peer's ID. As the peer ID is linked with the user's ID and therefore the one in database, we think that we must encode the peer ID into a shortened one that we can decode after.

We have thougth that a modification in the main program was needed. At least for create a variable that we can modify the peer id without doing a great modification of the program.

### In jxtaNode.java (Recommended modifications)
    private String PeerId;
   
    public void setPeerId()
    {
          PeerId= this.defaultPeerGroup.getPeerID().toURI().toString();
    }
    public void setPeerId(String newId)
    {
          PeerId= newId;
    }
    public String getPeerId() {
		return = PeerId;
	}


### In jxtaPeer.java (Recommended modifications)
    public void setUri(String newId) {
		node.setPeerId(String newId);
	}

     public void setUri() {
		node.setPeerId();
	}

    public String getUri() {
		return node.getPeerId();
	}

###In jxtaResilientService.java 
    public classe jxtaResilientService extenteds jxtaService
    {
        public void initAndStart(Peer peer){
            super(Peer);
            peer.setUri(short_id(Peer.getUri());
        }
    }

## 2. Send of the peer's unique ID
Create a ResilientAdvertisement with a string for the uid. This advertisement can be send at the init and start after the programmation of the uid. 

###In ResilientAdvertisement.java
    @ServiceName(name = "Resilient")
    public class ResilientAdvertisement extends AbstractAdvertisement implements ResilientAdvertisementInterface{

        @AdvertisementAttribute(indexed = true)
        private String uri;
	
        @Override
        public String getName() {
                return "Resilient";
        }

        @Override
        public String getAdvertisementType() {
                return null;
        }
	
        public String getUri() {
                return uri;
        }
	
        public void setUri(String uri) {
                this.uri= uri;
        }
    }

###In jxtaResilientService.java 
    public classe jxtaResilientService extenteds jxtaService
    {
        public void initAndStart(Peer peer){
            super(Peer);
            peer.setUri(short_id(Peer.getUri());
            ResilientAdvertisement Resilient_id= new ResilientAdvertisement;
            Resilient_id.setUri(peer.getUri());
            this.publishAdvertisement(Resilient_id);
        }
    }

## 3.Item's transition
For save the items of the peer used :
###


For get back the items of the peer used from other peers : 
 - The creation of an advertisement for each item who was create with the id of the peer like attribute 
 - Use of the findAllByAttribute for searching all the itemResilientAdvertisement with the id of our peer like attribute

###In ItemResilientAdvertisement.java 
    @ServiceName(name = "itemsResilient")
    public class ItemAdvertisement extends AbstractAdvertisement implements ItemAdvertisementInterface{

        @AdvertisementAttribute(indexed = true)
        private String title;
	
        @AdvertisementAttribute(indexed = true)
        private String id;

        @Override
        public String getName() {
            return "itemResilient";
        }

        @Override
        public String getAdvertisementType() {
            return null;
        }
	
        public String getTitle() {
            return title;
        }

        public void setTitle(String title) {
            this.title = title;
        }
    }

###In jxtaResilientSenderService.java
    public class JxtaItemsResilientSenderService extends JxtaService implements ItemRequestService{
        public static final String NAME = "itemsResilientSender";
	
        public JxtaItemsResilientSenderService() {
            this.name = NAME;
        }

        @Override
        public void sendRequest(String title, String who, String ...peerURIs) {
           MessagesGeneric m = new MessagesGeneric();	
            m.addField("type", "response");
            m.setWho(msg.getWho());
            ItemSyncManagerImpl im = new ItemSyncManagerImpl();
            Collection<Item> items = im.findAllByAttribute("id", msg.getMessage("id"));
            JsonTools<Collection<Item>> json = new JsonTools<>(new TypeReference<Collection<Item>>(){});
            m.addField("itemsResilient", json.toJson(items));	
        }
        @Override
        public void sendRequest(String title, String who, String ...peerURIs) {
            RequestItemMessage m = new RequestItemMessage();
            m.setTitle(title);
            m.setWho(who);
            m.setSource(this.peerUri);
            this.sendMessages(m, peerURIs);
        }  
    }  