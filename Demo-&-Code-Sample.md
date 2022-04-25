# Sample code
## Database
Sample code
https://github.com/CyberFramework/Contents-Creation-Platform/blob/main/final%20query%20save.sql

## Client Sync
```c#
void Update()
{
    MySqlDataAdapter adapter = new MySqlDataAdapter(modelUpdateQuery, sqlconn);
    adapter.Fill(httptable); // fill the datatable

    foreach (Transform child in ParentAnchor.transform)
    {
        // Sample = scene name.
        DataRow[] tf = httptable.Select("modelID = 'MSample" + child.name + "'");
        child.position = new Vector3(float.Parse(tf[0][1].ToString()), float.Parse(tf[0][2].ToString()), float.Parse(tf[0][3].ToString()));
        child.localEulerAngles = new Vector3(float.Parse(tf[0][4].ToString()), float.Parse(tf[0][5].ToString()), float.Parse(tf[0][6].ToString()));
        child.localScale = new Vector3(float.Parse(tf[0][7].ToString()), float.Parse(tf[0][8].ToString()), float.Parse(tf[0][9].ToString()));
          
    }

    httptable.Clear();
}
```

## Model Update Query
```c#
string modelUpdateQuery = "INSERT INTO model_status (modelID, positionX, positionY, positionZ, rotationX, rotationY, rotationZ, scaleX, scaleY, scaleZ) " +
    "VALUES (\"" + modelID + "\", " + ControlObject.selectedObject.transform.position.x + ", " + ControlObject.selectedObject.transform.position.y + ", " + ControlObject.selectedObject.transform.position.z
                + ", " + ControlObject.selectedObject.transform.localEulerAngles.x + ", " + ControlObject.selectedObject.transform.localEulerAngles.y + ", " + ControlObject.selectedObject.transform.localEulerAngles.z
                + ", " + ControlObject.selectedObject.transform.localScale.x + ", " + ControlObject.selectedObject.transform.localScale.y + ", " + ControlObject.selectedObject.transform.localScale.z + ") " +
                "ON DUPLICATE KEY UPDATE positionX = " + ControlObject.selectedObject.transform.position.x + ", positionY = " + ControlObject.selectedObject.transform.position.y + ", positionZ = " + ControlObject.selectedObject.transform.position.z
                + ", rotationX = " + ControlObject.selectedObject.transform.localEulerAngles.x + ", rotationY = " + ControlObject.selectedObject.transform.localEulerAngles.y + ", rotationZ = " + ControlObject.selectedObject.transform.localEulerAngles.z
                + ", scaleX = " + ControlObject.selectedObject.transform.localScale.x + ", scaleY = " + ControlObject.selectedObject.transform.localScale.y + ", scaleZ = " + ControlObject.selectedObject.transform.localScale.z + ";";
```
## Load Objects
```C#
    public void Start()
    {
        /* get Http list */
        httptable = new DataTable();
        httptable = selsql("SELECT * FROM model_obj_database;");

        DataColumn newColumn = new DataColumn("count", typeof(int)) { DefaultValue = 0 };
        httptable.Columns.Add(newColumn);

        GameObject Content = GameObject.Find("ObjectList");
        GameObject ButtonPrefab = GameObject.Find("SampleObject");

        ControlPanel = GameObject.Find("ControlPanel");

        Panel = GameObject.Find("ObjectListPanel");
        Panel.SetActive(false);

        LoadedObjectPanel = GameObject.Find("LoadedObjectListPanel");

        for (int i = 0; i < httptable.Rows.Count; i++)
        {
            GameObject newButton = Instantiate(ButtonPrefab);
            newButton.transform.SetParent(Content.transform, false);
            newButton.name = i.ToString();  // GameObject modelToSave = GameObject.Find(split_text[0] + split_text[1]);  // find object name
            newButton.transform.Find("IconAndText").GetComponentInChildren<TextMeshPro>().text = httptable.Rows[i][0].ToString(); // button text

            newButton.GetComponent<ButtonConfigHelper>().OnClick.AddListener(delegate {
                // select object

                buttonnumber = int.Parse(newButton.name.ToString());
                url = httptable.Rows[buttonnumber][1].ToString();
                Debug.Log(url);

                ObjSelectedAndRender();
                LoadedObjectPanel.GetComponent<LoadedObject>().ModelListButtonAdder(httptable.Rows[buttonnumber][0].ToString() + " " + httptable.Rows[buttonnumber][2].ToString());



            });
        }

        Content.GetComponent<GridObjectCollection>().UpdateCollection();

    }


    //ObjSelectedAndRender()
    IEnumerator DataPost()
    {
        WWWForm form = new WWWForm();
        UnityWebRequest www = UnityWebRequest.Post(url, form);
        yield return www.SendWebRequest(); // wait for request

        string mlturl = "https://people.sc.fsu.edu/~jburkardt/data/obj/vp.mtl";
        WWWForm formMLT = new WWWForm();
        UnityWebRequest wwwMLT = UnityWebRequest.Post(mlturl, formMLT);
        yield return wwwMLT.SendWebRequest(); // wait for request

        if (www.error == null) // after get reply
        {
            var textStream = new MemoryStream(Encoding.UTF8.GetBytes(www.downloadHandler.text)); // read textStream
            var mltStream = new MemoryStream(Encoding.UTF8.GetBytes(wwwMLT.downloadHandler.text)); // read textStream


            // (anchor pos, rotate, scale)
            var anchorPos = new Vector3(0.1f, 0.0f, 0.0f);
            var addedScale = new Vector3(0.5f, 0.5f, 0.5f);
            // var loadedObj = new OBJLoader().Load(textStream, addedScale); // OBJLoader.cs Load
            var loadedObj = new OBJLoader().Load(textStream, mltStream, addedScale);
            // <returns> Returns a GameObject represeting the OBJ file, with each imported object as a child. </returns>
            loadedObj.name = httptable.Rows[buttonnumber][0].ToString() + httptable.Rows[buttonnumber][2].ToString();


            ControlPanel.GetComponent<ControlObject>().selectedObjectName = loadedObj.name;

            ControlPanel.GetComponent<ControlObject>().positionX = loadedObj.transform.localPosition.x;
            ControlPanel.GetComponent<ControlObject>().positionY = loadedObj.transform.localPosition.y;
            ControlPanel.GetComponent<ControlObject>().positionZ = loadedObj.transform.localPosition.z;

            ControlPanel.GetComponent<ControlObject>().scaleX = loadedObj.transform.localScale.x;
            ControlPanel.GetComponent<ControlObject>().scaleY = loadedObj.transform.localScale.y;
            ControlPanel.GetComponent<ControlObject>().scaleZ = loadedObj.transform.localScale.z;

            ControlPanel.GetComponent<ControlObject>().rotationX = loadedObj.transform.localEulerAngles.x;
            ControlPanel.GetComponent<ControlObject>().rotationY = loadedObj.transform.localEulerAngles.y;
            ControlPanel.GetComponent<ControlObject>().rotationZ = loadedObj.transform.localEulerAngles.z;

            httptable.Rows[buttonnumber][2] = int.Parse(httptable.Rows[buttonnumber][2].ToString()) + 1;

            foreach (Transform child in loadedObj.transform.GetComponentInChildren<Transform>())
            {
                child.gameObject.AddComponent<MeshCollider>();
            }

        }
        else
        {
            Debug.Log("No reply");
        }

    }
```

## Object Control
```C#
    public void ChangeX()
    {
        if (btnState == 0) // Scale tab
            controlObject.selectedObject.transform.localScale = new Vector3(controlObject.scaleX * psX.sliderValue, controlObject.selectedObject.transform.localScale.y, controlObject.selectedObject.transform.localScale.z);
        else if (btnState == 1) // Position tab
            controlObject.selectedObject.transform.localPosition = new Vector3(controlObject.positionX + (psX.sliderValue - 2.5f) * 3, controlObject.selectedObject.transform.localPosition.y, controlObject.selectedObject.transform.localPosition.z);
        else // Rotation tab
            controlObject.selectedObject.transform.localEulerAngles = new Vector3(controlObject.rotationX + (psX.sliderValue * 36) - 90, controlObject.selectedObject.transform.localEulerAngles.y, controlObject.selectedObject.transform.localEulerAngles.z);
    }

```

# Demo Usage
## Contents Provider
1. Click Add Model
2. Select the model in the opened list
3. The model will added in the scene
4. Transform the model
5. Save Scene

## Host and Client
1. Run the app in same space
2. Host load the object or scene
3. Client load same things
4. Host edit the object
5. Client can see it

# Demo Result

# Project Improvement
Interaction Permissions:<br>
Implementation of the current demo level due to circumstances such as development deadline and budget.<br>
Currently, the first client accessing the content has the authority of the host, and only the host can interact with the object.<br>
Problems as like processing the case where several people manipulate one object at the same time, we had no choice but to take the following implementation method, is expected that future research can improve it in the same way as transferring host rights to another person.<br>