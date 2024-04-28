# Luaファイルから呼び出せる関数一覧

## Class ZW
<details>
<summary> int GetFieldMaxX() </summary>

</details>
<details>
<summary> int GetFieldMaxY()  </summary>

</details>
<details>
<summary> int GetOrderNumber()   </summary>

</details>
<details>
<summary> PowerEntity GetPower(int number)   </summary>

</details>
<details>
<summary> List<IPowerBase> GetPowers()   </summary>

</details>
<details>
<summary> UnitEntity GetUnit(int x, int y)   </summary>

</details>
<details>
<summary>  UnitEntity GetUnit(int x, int y)  </summary>
</details>
<details>
<summary>  UnitEntity GetSelectUnit()  </summary>
</details>
<details>
<summary>  Point GetSelectPoint()  </summary>
</details>
<details>
<summary>  UnitEntity GetUnitBP(int index)  </summary>
</details>
<details>
<summary>  void DeleteUnit(int x, int y)  </summary>
</details>
<details>
<summary> void PointChange(int x1, int y1, int x2, int y2) </summary>
</details>
<details>
<summary> void SummonUnit(int x, int y, int index, int ownerIndex) </summary>
</details>
<details>
<summary> void AbilityChange(int x, int y, string abilityName, int value) </summary>
</details>
<details>
<summary> int Make(UnitEntity unit) </summary>
</details>
<details>
<summary> void MessageShow(string text) </summary>
</details>
<details>
<summary> void TurnEnd() </summary>
</details>
<details>
<summary> void PowerLose(int powerIndex) </summary>
</details>
<details>
<summary> void GameEnd() </summary>
</details>
<details>
<summary> int Random(int min, int max)</summary>
</details>

	
## Class ZE
<details>
<summary> void Wait(int waitTime) </summary>
</details>
<details>
<summary> void ClickSkip(int startTime, int skipAfterTime)</summary>
</details>
<details>
<summary> void WaitClick(int stopTime)</summary>
</details>
<details>
<summary> string MakeImage(string id, string imageName, string canvasType, int startTime, int endTime)
</summary>
</details>
<details>
<summary> string MakeText(string id, string message, string canvasType, int startTime, int endTime)
</summary>
</details>
<details>
<summary> void MoveEffect(string id, int x, int y, int startTime, int endTime) </summary>
</details>
<details>
<summary> void ColorChangeText(string id, string colorStr, int startTime, int endTime) </summary>
</details>
<details>
<summary> void ColorChangeImage(string id, string colorStr, int startTime, int endTime)
</summary>
</details>
<details>
<summary> void SizeChange(string id, int width, int height, int startTime, int endTime)
</summary>
</details>
<details>
<summary> void FontSizeChange(string id, int fontSize, int startTime) </summary>
</details>
<details>
<summary> void InvisibleUnit(int x, int y, int startTime, int endTime) </summary>
</details>
<details>
<summary> void InvisibleUnitAll(int startTime, int endTime) </summary>
</details>
<details>
<summary> void SoundPlay(string soundName, int startTime) </summary>
</details>