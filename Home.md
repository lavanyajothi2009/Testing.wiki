package Test.Practise;

import java.io.File;
import java.io.IOException;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Iterator;
import java.util.List;
import java.util.Map;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;

import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.NamedNodeMap;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.SAXException;

public class TestMethod {

	
public static String DynamicUserInputpageName="Login";
static boolean IsPageFoundFlag=false;

	public static void main(String[] args) throws ParserConfigurationException, SAXException, IOException {
		
		File xmlPath=new File("C:\\Users\\rl\\workspace\\Practise\\src\\main\\java\\Utility\\OR.xml");
		DocumentBuilderFactory dbFactory=DocumentBuilderFactory.newInstance();
		DocumentBuilder dBuilder=dbFactory.newDocumentBuilder();
		Document doc=dBuilder.parse(xmlPath);
		doc.getDocumentElement().normalize();
		System.out.println("Root element :"+doc.getDocumentElement().getNodeName() + "  Key value of Browser is " + doc.getDocumentElement().getAttribute("Key") );
		NodeList TotalPageTagNodes=doc.getElementsByTagName("Page");
		System.out.println("Number of Page tags in Browser =  " + TotalPageTagNodes.getLength());
		fetchPageNodeElements(TotalPageTagNodes);
		getObjectvalues();
	}
		
	private static  void fetchPageNodeElements(NodeList TotalPageTagNodes) {
		//List<Map<String,Map<String,String>>> listValues=new ArrayList();
		//Map<String, Map<String,String>> childNodeAttributesAndValues=new HashMap<String, Map<String,String>>();
		
		/*
		 * Iterating the page tag nodes under the browser
		 */
		for(int i=0;i<TotalPageTagNodes.getLength();i++){
			Node NthpageTag =TotalPageTagNodes.item(i);
			if(NthpageTag.hasAttributes()){
			Element e=(Element)NthpageTag;
			if(e.getAttribute("Key").equals(DynamicUserInputpageName)){
				if(NthpageTag.getNodeType()==Node.ELEMENT_NODE){
					//System.out.println("Nth page Node name is  " + NthpageTag.getNodeName()+"; value = "+  NthpageTag.getTextContent());
					
									NodeList ChildElements = NthpageTag.getChildNodes();
									if(NthpageTag.hasChildNodes()){
										
										List<Map<String,String>> listValues=new ArrayList<Map<String,String>>(); // List that stores child attributes of all child in a page
										
										/*
										 * Iterating child nodes under a page tag
										 */
									for(int j=0;j<ChildElements.getLength();j++){
										Map<String,String> subAttributesOfAChild = new HashMap<String, String>(); //Map that stores Attribute and its value of each child node
										Node childTagNode=ChildElements.item(j);
										if(childTagNode.getNodeType()==Node.ELEMENT_NODE){
											Element child=(Element)childTagNode;
											NamedNodeMap childAttributes = child.getAttributes();
											subAttributesOfAChild.put("Type Of WebElement", child.getNodeName());
											
											/*
											 * Iterating child attributes of each child node
											 */
											for(int k=0;k<childAttributes.getLength();k++){
												Node ChildAttriNode=childAttributes.item(k);
												subAttributesOfAChild.put(ChildAttriNode.getNodeName(), ChildAttriNode.getNodeValue());			
													}
											listValues.add(subAttributesOfAChild);
											//System.out.println("Sub Map1 values are --> " + subAttributesOfAChild);
								
												}
											}	
									System.out.println("L1 -->>>> " + listValues);
								}
				IsPageFoundFlag=true;
				break;
						}	
			else{
				System.out.println(DynamicUserInputpageName + "Page is not found");
			}
			
			}	
			
		}	
		}
	}
	
	public static Map<String,List<String>> getObjectvalues(){
		Map<String, List<String>> FinalMapObjects=new HashMap<>();
		//System.out.println("List --> " + listValues);
	//	for(int l=0;l<listValues.size();l++){
			
			
			
//			Map<String,String> myMapValues=listValues.get(l);
//			for(Map.Entry<String, String> entry:myMapValues.entrySet()){
//			System.out.println(entry.getKey() + " = " + entry.getValue());
//			
//			
//			List<String> ObjectProperties=new ArrayList<String>();
//			ObjectProperties.add(entry.getValue());
		
		return FinalMapObjects;
			
		}
	}


