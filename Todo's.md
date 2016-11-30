Our project is still on the theorical step and block at the start of the program. But we could project a vision on what we should have do, if we have succes the firsts step of programming.

Each section will describe what we could use, and we will try to explain it here.

## 1. Creation of the unique ID
We could change the peer's id in uid but when we do this, we don't use any particular information of the peer for this uid. However, the only ones modification of this uid can't be save on the peer, so the base needs to be changed in order to create a variable which can be modified since jxtaNode.java instead of only recover his id.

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

## 3. Id sender
For the peer used :
###


For other peers :
###




## 4.Item's transition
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
    public class JxtaItemsSenderService extends JxtaService implements ItemRequestService{
	public static final String NAME = "itemsSender";
	
	public JxtaItemsSenderService() {
		this.name = NAME;
	}
	
	private Messages getResponseMessage(Messages msg) {
		MessagesGeneric m = new MessagesGeneric();
		
		m.addField("type", "response");
		m.setWho(msg.getWho());
		ItemSyncManagerImpl im = new ItemSyncManagerImpl();
		Collection<Item> items = im.findAllByAttribute("title", msg.getMessage("title"));
		JsonTools<Collection<Item>> json = new JsonTools<>(new TypeReference<Collection<Item>>(){});
		m.addField("items", json.toJson(items));
		
		return m;
	}
	
	@Override
	public void sendRequest(String title, String who, String ...peerURIs) {
		RequestItemMessage m = new RequestItemMessage();
		m.setTitle(title);
		m.setWho(who);
		m.setSource(this.peerUri);
		this.sendMessages(m, peerURIs);
	}
	
	@Override
	public void pipeMsgEvent(PipeMsgEvent event) {
		Messages message = toMessages(event.getMessage());
		if(message.getMessage("type").equals("response")) {
			super.pipeMsgEvent(event);
			return;
		}
		
		this.sendMessages(getResponseMessage(message), message.getMessage("source"));
		
	}
    }