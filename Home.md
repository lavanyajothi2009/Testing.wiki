package Test.Practise;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class MapOfMapConcept {
	static Map<String, String> submap1 = new HashMap<String, String>();
	
	
	
	static List<Map<String,String>> finalList=new ArrayList<>();
	
	static Map<String, List<String>> myMapObjects=new HashMap<>();
	
	List<String> l1=new ArrayList<String>();
	
	public static void main(String[] args) {
		multipleMaps();
		
		List<String> ObjectValues=new ArrayList<String>();
		
		//System.out.println("List --> " + finalList);
		for(int i=0;i<finalList.size();i++){
			System.out.println(" List Args at index i " + finalList.get(i));
			if(finalList.get(i).containsKey("A")){
				String KeyOfMap=finalList.get(i).get("A");
				if(finalList.get(i).containsKey("C") && finalList.get(i).containsKey("B") && finalList.get(i).containsKey("E")){
					ObjectValues.add(finalList.get(i).get("C"));
					ObjectValues.add(finalList.get(i).get("B"));
					ObjectValues.add(finalList.get(i).get("E"));	
					System.out.println("String key is " + KeyOfMap);
					myMapObjects.put(finalList.get(i).get("A"), ObjectValues);
					
				}
				
				System.out.println("Map Objects  " + myMapObjects);
			}
			else{
				System.out.println("Object is not found");
			}
		}
		
		//System.out.println("My Map Objects are " + myMapObjects);
	}
	
	public static void multipleMaps(){
		List<Map<String, Map<String,String>>> list_Values=new ArrayList<Map<String, Map<String, String>>>();
		
		for(int i=0;i<5;i++){
		Map<String, Map<String,String>> childNodeAttributesAndValues=new HashMap<>();
		submap1.put("A", "aaa");
		submap1.put("C", "ccc");
		submap1.put("E", "eee");
		submap1.put("B", "bbb");
		childNodeAttributesAndValues.put("Alphabets", submap1);
		finalList.add(submap1);
		
		//System.out.println(childNodeAttributesAndValues);
		list_Values.add(childNodeAttributesAndValues);
		}
		
		//System.out.println("list is --->   " + finalList);
		
		
		
	}

}
