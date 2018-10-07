package Test.Practise;

import java.io.File;
import java.io.IOException;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.NamedNodeMap;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.SAXException;

public class TestMethod {

	
public static String DynamicUserInputpageName="Login";
static boolean IsPageFoundFlag=false;
static List<Map<String,String>> MasterListOfAllObjectsOfPage=new ArrayList<Map<String,String>>(); // List that stores child attributes of all child in a page

static WebDriver driver;

public static WebElement findElement(int x,String Locatorpath){
	WebElement element =null;
	switch (x){
	case 1:
		element=driver.findElement(By.id(Locatorpath));
		break;
	case 2:
		element=driver.findElement(By.className(Locatorpath));
		break;
	case 3:
		element=driver.findElement(By.name(Locatorpath));
		break;
	case 4:
		element=driver.findElement(By.tagName(Locatorpath));
		break;
	case 5:
		element=driver.findElement(By.xpath(Locatorpath));
		break;
	case 6:
		element=driver.findElement(By.cssSelector(Locatorpath));
		break;
	case 7:
		element=driver.findElement(By.linkText(Locatorpath));
		break;
	case 8:
		element=driver.findElement(By.partialLinkText(Locatorpath));
		break;
		}
	return element;	
	}
	public static final List<String> CheckLocatorType(){
		 List<String> ListOfLocatorTypes=new ArrayList<String>();
		 ListOfLocatorTypes.add("ID");
		 ListOfLocatorTypes.add("xpath");
		 ListOfLocatorTypes.add("name");
		 ListOfLocatorTypes.add("classname");
		 ListOfLocatorTypes.add("LinkText");
		 ListOfLocatorTypes.add("partialLinkText");
		 ListOfLocatorTypes.add("CSS");
		return ListOfLocatorTypes;
	}
	
	public static final List<String> CheckElementType(){
		List<String> ListOfElementsType=new ArrayList<String>();
		ListOfElementsType.add("WebElement");
		ListOfElementsType.add("WebEdit");
		ListOfElementsType.add("WebList");
		ListOfElementsType.add("WebButton");
		return ListOfElementsType;
	}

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
											MasterListOfAllObjectsOfPage.add(subAttributesOfAChild);
											//System.out.println("Sub Map1 values are --> " + subAttributesOfAChild);			
												}
											}	
									//System.out.println("L1 -->>>> " + listValues);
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
		Map<String,List<String>> myMapOfObjects=new HashMap<>(); // Map which will have a Object mapped to its attributes of all objects in a page
		
		/*
		 * List that has the possible types of Locator, this will be compared with the object attributes and finds out the type of the Object Locator type
		 */
		List<String> locators= CheckLocatorType();
		
		/*
		 * List that has the possible types Elements, this will be compared with the object attributes and finds out the type of the Object Element type
		 */
		List<String> typeOfElements=CheckElementType();
		
		System.out.println("L1 -->> " + MasterListOfAllObjectsOfPage);
		
		/*
		 * Iterating the List - final list which consists of all Objects of a Page
		 */
		for(int i=0;i<MasterListOfAllObjectsOfPage.size();i++){
			
			/*
			 * List - sortedListValues to get the Attributes of an Object in ordered way which should capture 0 -Key, 1- LogicalName, 2- Locator, 3-TypeOfElement
			 */
			
			List<Map<String,String>> sortListValues=new ArrayList<>();
			
			
			Map<String,String> SingleMapObject=MasterListOfAllObjectsOfPage.get(i); 
			
			List<Map<String,String>> tempList=new ArrayList<>(); // temp list which captures all attributes of single object 
			
			for(Map.Entry<String, String> mapItr:SingleMapObject.entrySet()){
				Map<String,String> tempMap=new HashMap<String,String>(); // temp map which gets each attributes and its values of an object
				tempMap.put(mapItr.getKey(), mapItr.getValue());
				tempList.add(tempMap);
				//System.out.println("Temp map" + tempMap);
			}
			System.out.println("Temp List -->> " + tempList);	
			for(int list=0;list<tempList.size();list++){
				//System.out.println("Temp list per iteration --->>  " + l1.get(list));
				if(tempList.get(list).containsKey("Key")){
					sortListValues.add(tempList.get(list));
				}
			}
			for(int list=0;list<tempList.size();list++){
				if(tempList.get(list).containsKey("LogicalName")){
					sortListValues.add(tempList.get(list));
				}
			}
			for(int list=0;list<tempList.size();list++){
				for(int j=0;j<locators.size();j++){
					if(tempList.get(list).containsKey(locators.get(j))){
						sortListValues.add(tempList.get(list));
					}
				}
			}
			for(int list=0;list<tempList.size();list++){
				for(int e=0;e<typeOfElements.size();e++){
					if(tempList.get(list).containsValue(typeOfElements.get(e))){
						sortListValues.add(tempList.get(list));
					}
				}
			}
			System.out.println("sorted list -->> " + sortListValues);
			
			//for(int f=0;f<sortListValues.size();f++){
				
				List<String> ObjectValues=new ArrayList<String>(); // List that will store Attribute values of an object
				
				//System.out.println("Values in sorted are -->  " + sortListValues.get(f));
				ObjectValues.add(sortListValues.get(1).get("LogicalName"));
				Map<String, String> LocatorValueAndpair = sortListValues.get(2);
				for(Map.Entry<String, String> LocKeypair:LocatorValueAndpair.entrySet()){
					ObjectValues.add(LocKeypair.getKey());
					ObjectValues.add(LocKeypair.getValue());
				}
				Map<String, String> ElementType = sortListValues.get(3);
				for(Map.Entry<String, String> ElementPair:ElementType.entrySet()){
					ObjectValues.add(ElementPair.getValue());
				}
				
				//System.out.println("Object Values in the List -->> " + ObjectValues);
				myMapOfObjects.put(sortListValues.get(0).get("Key"), ObjectValues);
				
//			}
			
			}
		System.out.println("Final Map is " + myMapOfObjects);

		return myMapOfObjects;
	}
	
}


