### PlayerAttribute
```java
//PlayerData
public final HashMap<String, HashMap<String, Integer>> addAttrib = new HashMap<>();
//使用
PlayerData data = SkillAPI.getData(player);
HashMap map = new HashMap<String,Integer>();
map.put("风元素伤害" , 5);
data.addAttrib["插件名_源"] = map
```
+ 我知道这违反了原则 但是public使此功能更加灵活...
+ 直接去操作本map就可以了
+ 源为你的插件需要的容器 请使用[插件名_自定义]来操作