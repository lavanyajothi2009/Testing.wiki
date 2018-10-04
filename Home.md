Welcome to the Testing wiki!

public class sample {
	public static String pageName="Login";
	
	Map<String, List<String>> map=new HashMap<String, List<String>>();
	
	public static void main(String[] args) throws ParserConfigurationException, SAXException, IOException {
		File xmlPath=new File("C:\\Users\\rl\\workspace\\Practise\\src\\main\\java\\Utility\\OR.xml");
		DocumentBuilderFactory dbFactory=DocumentBuilderFactory.newInstance();
		DocumentBuilder dBuilder=dbFactory.newDocumentBuilder();
		Document doc=dBuilder.parse(xmlPath);
		doc.getDocumentElement().normalize();
		System.out.println("Root element :"+doc.getDocumentElement().getNodeName() +doc.getDocumentElement().getAttribute("Key") );
		NodeList pagetagnodes=doc.getElementsByTagName("Page");
		System.out.println("Number of Page tags in Browser =  " + pagetagnodes.getLength());
//		fetchPageNodeElements(pagetagnodes);
		for(int i=0;i<pagetagnodes.getLength();i++){
			Node NthpageTag =pagetagnodes.item(i);
			//System.out.println("child node is " + Npage.getNodeName());
				if(NthpageTag.getNodeType()==Node.ELEMENT_NODE){
					System.out.println("Nth page Node name is  " + NthpageTag.getNodeName()+"; value = "+  NthpageTag.getTextContent());
					//check all attributes
						if(NthpageTag.hasAttributes()){
							Element e=(Element)NthpageTag;
							System.out.println("Key Value of page is "+ e.getAttribute("Key"));
							//if(e.getAttribute("Key").equalsIgnoreCase(pageName)){
								if(NthpageTag.hasChildNodes()){
									NodeList ChildElements = NthpageTag.getChildNodes();
									for(int j=0;j<ChildElements.getLength();j++){
										Node childTagNode=ChildElements.item(j);
										if(childTagNode.getNodeType()==Node.ELEMENT_NODE){
											Element child=(Element)childTagNode;
											NamedNodeMap childAttributes = child.getAttributes();
											System.out.println("Node name of child Attribute " +child.getNodeName());
											for(int k=0;k<childAttributes.getLength();k++){
												Node ChildAttriNode=childAttributes.item(k);
												System.out.println(ChildAttriNode.getNodeName()+ " = " + ChildAttriNode.getNodeValue());	
													}
												}
											}	
										}
								}
						}			
				}					
	}
	
	public static void getLocatorOftheObject(String objectName){
		
		
	}
	
	
	public static void loadAttributesOfAPage(){
		
		
	}
	

