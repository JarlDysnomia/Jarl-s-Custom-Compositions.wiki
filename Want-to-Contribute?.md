### Want to add a composition to the mod?

1. First, add a player and seat them in the middle of the composition.
2. Open `Debug Console` and run the code below, changing the fields of the first four lines.

```sqf
   _nameOfCompositionFirstGroup = "NAME_OF_COMPOSITION_CLASSNAME_HERE";   
   _nameOfCompositionSecondGroup = "Camps";    
   _nameOfComposition = "ION_Camp_1";       
   _range = 500;                           
 
   _filterAmmoboxes = true;               
 
 
   _classNameOfCompositionFirstGroup = []; 
   _classNameOfCompositionSecondGroup = []; 
   _classNameOfComposition = []; 
   { 
       if(_x == 32) then 
       { 
           _classNameOfCompositionFirstGroup set[count _classNameOfCompositionFirstGroup, 95]; 
       } 
       else 
       { 
           _classNameOfCompositionFirstGroup set[count _classNameOfCompositionFirstGroup, _x]; 
       }; 
       false 
   }count toArray _nameOfCompositionFirstGroup; 
   _classNameOfCompositionFirstGroup = toString _classNameOfCompositionFirstGroup; 
   { 
       if(_x == 32) then 
       { 
           _classNameOfCompositionSecondGroup set[count _classNameOfCompositionSecondGroup, 95]; 
       } 
       else 
       { 
           _classNameOfCompositionSecondGroup set[count _classNameOfCompositionSecondGroup, _x]; 
       }; 
       false 
   }count toArray _nameOfCompositionSecondGroup; 
   _classNameOfCompositionSecondGroup = toString _classNameOfCompositionSecondGroup; 
   { 
       if(_x == 32) then 
       { 
           _classNameOfComposition set[count _classNameOfComposition, 95]; 
       } 
       else 
       { 
           _classNameOfComposition set[count _classNameOfComposition, _x]; 
       }; 
       false 
   }count toArray _nameOfComposition; 
   _classNameOfComposition = toString _classNameOfComposition; 
   _strArr = toArray format["class CfgGroups%7{%7%8class Empty%7%8{%7%8%8side = 8;%7%8%8name = ""Compositions"";%7%8%8class %4%7%8%8{%7%8%8%8name = ""%1"";%7%8%8%8class %5%7%8%8%8{%7%8%8%8%8name = ""%2"";%7%8%8%8%8class %6%7%8%8%8%8{%7%8%8%8%8%8name = ""%3"";%7", _nameOfCompositionFirstGroup, _nameOfCompositionSecondGroup, _nameOfComposition, _classNameOfCompositionFirstGroup, _classNameOfCompositionSecondGroup, _classNameOfComposition, toString [13,10], toString [9]]; 
   { 
       _flag = false; 
       _typeX = typeOf _x; 
       if(_typeX == "Rabbit_F") then {_flag = true;}; 
       if(_typeX == "Snake_random_F") then {_flag = true;}; 
       if(_typeX == "GroundWeaponHolder") then {_flag = true;}; 
       if(_x == player) then {_flag = true;}; 
       if(_filterAmmoboxes && {_x isKindOf "ReammoBox_F"}) then {_flag = true}; 
       if(!_flag) then 
       { 
           _nulledPosition = [(position _x select 0) - (position player select 0), (position _x select 1) - (position player select 1), (position _x select 2) - (position player select 2)]; 
           _strArr = _strArr + toArray(format["%8%8%8%8%8class Object%1 {side=8;vehicle=""%2"";rank="""";position[]={%3,%4,%5};dir=%6;};%7", _forEachIndex, _typeX, _nulledPosition select 0, _nulledPosition select 1, _nulledPosition select 2, direction _x, toString [13,10], toString [9]]); 
       }; 
   }forEach  nearestObjects [position player, ["all"], _range]; 
   _strArr = _strArr + toArray format["%2%2%2%2};%1%2%2%2};%1%2%2};%1%2};%1};", toString [13,10], toString [9]]; 
   copyToClipBoard toString _strArr;
``` 

**The code of importance is the first six lines.**
*What do they each mean?*

```sqf
   _nameOfCompositionFirstGroup = "ionCamp1";   // Class-name of your composition.
   _nameOfCompositionSecondGroup = "Camps";     // Category your composition belongs in.
   _nameOfComposition = "ION Camp 1";           // Plain-text name of your composition.  
   _range = 500;                                // Range that the script will copy objects within.
 
   _filterAmmoboxes = true;                     // Anything below and including this is not important.
```
3.
* **Class-name of your composition:** This is the class-name of your composition as seen in code. This should adhere to camelCase rules.
* **Category your composition belongs in:** This is the category your composition belongs in. See the Wiki Page on Categories to avoid adding your own.
* **Plain-text name of your composition:** This should be the name of your composition as it appears in-game.
* **Range that the script will copy objects within:** Self-explanatory. Adjust as necessary for bigger compositions. Preferably, **copy your maps on an empty terrain like VR**.

4. *When executed, a code like the one below will be added to your clipboard.*
You can now use it in the mod!

```sqf
class CfgGroups
{
	class Empty
	{
		side = 8;
		name = "Compositions";
		class ionCamp1
		{
			name = "ionCamp1";
			class Camps
			{
				name = "Camps";
				class ION_Camp_1
				{
					name = "ION Camp 1";
					class Object1 {side=8;vehicle="Land_WoodenLog_F";rank="";position[]={1.8606,-0.414551,-0.0014143};dir=77.224;};
					class Object2 {side=8;vehicle="Land_Axe_F";rank="";position[]={-1.50269,-1.21338,-0.00479984};dir=248.022;};
					class Object3 {side=8;vehicle="Land_Camping_Light_F";rank="";position[]={1.80396,-0.495117,-0.00468636};dir=76.301;};
					class Object4 {side=8;vehicle="Land_TinContainer_F";rank="";position[]={2.22412,-0.0292969,-0.000226021};dir=237.497;};
					class Object5 {side=8;vehicle="Land_Campfire_F";rank="";position[]={1.93286,1.521,0.0285597};dir=26.9091;};
					class Object6 {side=8;vehicle="Land_WoodPile_F";rank="";position[]={-2.41479,-1.53955,-0.00143909};dir=1.20355;};
					class Object7 {side=8;vehicle="Land_CanisterFuel_F";rank="";position[]={-1.55737,-2.30566,-0.00141859};dir=35.7721;};
					class Object8 {side=8;vehicle="Land_WoodenBox_F";rank="";position[]={0.22168,3.21387,-0.00143909};dir=135.19;};
					class Object9 {side=8;vehicle="Land_Canteen_F";rank="";position[]={5.13599,-2.37939,-0.0141525};dir=17.1806;};
					class Object10 {side=8;vehicle="Land_Basket_F";rank="";position[]={5.81567,-3.77783,-0.00143862};dir=161.779;};
					class Object11 {side=8;vehicle="Land_TentA_F";rank="";position[]={6.84302,-2.20752,-0.00143909};dir=118.2;};
					class Object12 {side=8;vehicle="Land_TentA_F";rank="";position[]={7.30981,1.63818,-0.00143909};dir=87.3948;};
					class Object13 {side=8;vehicle="Land_Sack_F";rank="";position[]={6.81958,-3.57666,-0.00145197};dir=18.1445;};
					class Object14 {side=8;vehicle="Land_TentA_F";rank="";position[]={6.31958,5.22217,-0.00143909};dir=57.6576;};
					class Object15 {side=8;vehicle="Land_CanisterPlastic_F";rank="";position[]={-2.45972,10.1245,-0.00143909};dir=196.461;};
					class Object16 {side=8;vehicle="Land_DuctTape_F";rank="";position[]={-1.83081,10.312,-0.00143909};dir=99.5802;};
					class Object17 {side=8;vehicle="Land_BakedBeans_F";rank="";position[]={0.942627,10.6401,-0.00143528};dir=37.7821;};
					class Object18 {side=8;vehicle="Land_Shovel_F";rank="";position[]={-1.2583,10.6343,0.0228567};dir=36.6666;};
					class Object19 {side=8;vehicle="Land_RiceBox_F";rank="";position[]={1.15356,10.6479,-0.00142431};dir=352.651;};
					class Object20 {side=8;vehicle="Land_CerealsBox_F";rank="";position[]={1.91528,10.6558,-0.00143671};dir=92.0059;};
					class Object21 {side=8;vehicle="Land_GasCooker_F";rank="";position[]={3.47583,10.3237,-0.00143909};dir=130.562;};
					class Object22 {side=8;vehicle="Land_CerealsBox_F";rank="";position[]={1.73169,10.7651,-0.00141811};dir=67.7554;};
					class Object23 {side=8;vehicle="Land_RiceBox_F";rank="";position[]={0.966064,10.8862,-0.00142527};dir=50.8693;};
					class Object24 {side=8;vehicle="Land_BottlePlastic_V2_F";rank="";position[]={1.21533,10.873,-0.00157356};dir=73.8914;};
					class Object25 {side=8;vehicle="Land_Canteen_F";rank="";position[]={2.78833,10.8354,-0.00142145};dir=340.469;};
					class Object26 {side=8;vehicle="Land_CanisterPlastic_F";rank="";position[]={-1.99292,11.0171,-0.00143909};dir=243.841;};
					class Object27 {side=8;vehicle="Land_BagFence_Round_F";rank="";position[]={-8.56714,-8.0415,-0.00274038};dir=4.48306;};
					class Object28 {side=8;vehicle="Land_BagFence_Round_F";rank="";position[]={-2.68823,11.4976,-0.00274038};dir=136.002;};
					class Object29 {side=8;vehicle="Land_BagFence_Short_F";rank="";position[]={8.10864,-8.31299,-0.00243902};dir=179.445;};
					class Object30 {side=8;vehicle="Land_BagFence_Round_F";rank="";position[]={-10.2292,-6.02197,-0.00274038};dir=93.854;};
					class Object31 {side=8;vehicle="Land_BagFence_Short_F";rank="";position[]={10.0754,-6.10986,-0.00243902};dir=259.241;};
					class Object32 {side=8;vehicle="Land_Sacks_heap_F";rank="";position[]={3.99341,11.0894,-0.00143909};dir=22.6568;};
					class Object33 {side=8;vehicle="Land_BagFence_Long_F";rank="";position[]={0.126221,11.9487,-0.00243902};dir=358.245;};
					class Object34 {side=8;vehicle="Land_BagFence_Short_F";rank="";position[]={9.63989,-7.54932,-0.00243902};dir=131.627;};
					class Object35 {side=8;vehicle="Land_BagFence_Long_F";rank="";position[]={3.04419,12.0327,-0.00243902};dir=358.245;};
					class Object36 {side=8;vehicle="Land_BagFence_Round_F";rank="";position[]={5.79028,11.6421,-0.00274038};dir=222.772;};
				};
			};
		};
	};
};
```