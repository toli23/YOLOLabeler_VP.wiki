# Classes and data explained
In this section we will how the data is structured and what classes are used for our project. The main class that stores the most important information is `public class Scene` which contains variety of information and custom classes like `public class ImageBoxes`, `public class ClassesDoc`, `public class ActionStack` and `public class MyPoint`:
```c#
/// <summary>
    /// Main class used to Save/Load project
    /// </summary>
    [ProtoContract]
    public class Scene
    {
        /// <summary>
        /// List containing the path to each image
        /// </summary>
        [ProtoMember(1)]
        public List<string> PicturePaths { get; set; }
        /// <summary>
        /// List containing the rectangles for each image
        /// </summary>
        [ProtoMember(2)]
        public List<ImageBoxes> ImageBoxes { get; set; }
        /// <summary>
        /// Contaning the X,Y coordinates when the mouse is clicked for the first time
        /// </summary>
        [ProtoMember(3)]
        public MyPoint StartPos { get; set; }
        /// <summary>
        /// Contaning the X,Y coordinates when the mouse is clicked for the second time
        /// </summary>
        [ProtoMember(4)]
        public MyPoint EndPos { get; set; }
        /// <summary>
        /// Contaning the X,Y coordinates of pointer of the mouse on the picture
        /// </summary>
        [ProtoMember(5)]
        public MyPoint currentPoint { get; set; }
        /// <summary>
        /// Index of picture currently showing
        /// </summary>
        [ProtoMember(6)]
        public int currentPic { get; set; }
        /// <summary>
        /// Value singalizing if we are drawing or not
        /// </summary>
        [ProtoMember(7)]
        public bool isDrawing { get; set; }
        /// <summary>
        /// Width of the picture box
        /// </summary>
        [ProtoMember(8)]
        public int Width { get; set; }
        /// <summary>
        /// Height of the picture box
        /// </summary>
        [ProtoMember(9)]
        public int Height { get; set; }
        /// <summary>
        /// Contains information about the colors and classes (labels) names
        /// </summary>
        [ProtoMember(10)]
        public ClassesDoc cd { get; set; }
        /// <summary>
        /// Width of the border of the rectangle
        /// </summary>
        [ProtoMember(11)]
        public float PenWidth { get; set; }
        /// <summary>
        /// Value representing if crosshairs are enabled
        /// </summary>
        [ProtoMember(12)]
        public bool CrosshairsEnabled { get; set; }
        /// <summary>
        /// List containing a stack of actions for each image
        /// </summary>
        [ProtoMember(13)]
        public List<ActionStack> UndoList{ get; set; }
}
```
The `public class ImageBoxes` contains the rectangles drawn and their position for each image:
```c#
    /// <summary>
    /// Holds the rectangles for an image
    /// </summary>
    [ProtoContract]
    public class ImageBoxes
    {
        /// <summary>
        /// Key: Serializable Rectangle, Value: Color as int
        /// </summary>
        [ProtoMember(1)]
        public Dictionary<MyRectangle, int> BBoxes {get; set;}
    }
```
The `public class ClassesDoc` contains information about the color and the labels, with additional information about the offset of color buttons:
```c#
    ///<sumary>
    /// Holds information about the colors for each class label
    ///</summary>
    [ProtoContract]
    public class ClassesDoc
    {
        /// <summary>
        /// Initial Top offset from labels panel
        /// </summary>
        [ProtoMember(1)]
        public int InitTop { get; set; }
        /// <summary>
        /// Left offset from labels panel
        /// </summary>
        [ProtoMember(2)]
        public int InitLeft { get; set; }
        /// <summary>
        /// Current top offset from labels panel
        /// </summary>
        [ProtoMember(3)]
        public int CurrTop { get; set; }
        /// <summary>
        /// Holds a pair of color value and class label
        /// Key: Color as int, value: tuple of class name, index
        /// </summary>
        [ProtoMember(4)]
        public Dictionary<int, Tuple<string, int>> ClassObjects { get; set; }
   }
```
The `public class ActionStack` contains the drawn rectangles for each image and helps in removing a rectangle with the command `Undo`:
```c#
    /// <summary>
    /// Stack class containing the actions (Rectangles) for each image
    /// </summary>
    [ProtoContract]
    public class ActionStack
    {
        [ProtoMember(1)]
        public List<MyRectangle> DrawnRectangles { get; set; }
    }
``` 
There are also `public class MyRectangle` and `public class MyPoint` that are sort of surrogate classes for the `Rectangle` and `Point` structs from `System.Drawing` respectively.
#### Serialization/Deserialization
In the code we used `[ProtoContract]` and `[ProtoMember]` in order to be able to serialize our classes. These are required by the `protobuf-net` package that can be seen [here](https://github.com/protobuf-net/protobuf-net).
#### Saving Labels
When we want to save rectangles (annotations) we call the `public void SaveLabels()` method from the `public class Scene`. The calculation can be seen here:
```c#
        /// <summary>
        /// Saves a .txt label file for the given image
        /// </summary>
        public void SaveLabels()
        {
            List<string> rows = new List<string>();
            float dw = 1.0f / Width;
            float dh = 1.0f / Height;
            Dictionary<MyRectangle, int> boxes = ImageBoxes[currentPic].GetBoxes();
            foreach(KeyValuePair<MyRectangle, int> pair in boxes)
            {
                int cls_ind = cd.ClassObjects[pair.Value].Item2;
                float x = (pair.Key.X + (pair.Key.X + pair.Key.Width)) / 2.0f;
                float y = (pair.Key.Y + (pair.Key.Y + pair.Key.Height)) / 2.0f;
                x *= dw;
                float w = pair.Key.Width * dw;
                y *= dh;
                float h = pair.Key.Height * dh;
                rows.Add(string.Format("{0} {1} {2} {3} {4}", cls_ind, x, y, w, h));
            }

            string FileName = Path.GetFileNameWithoutExtension(PicturePaths[currentPic]) + ".txt";
            if (!Directory.Exists("labels"))
            {
                Directory.CreateDirectory("labels");
            }
            File.WriteAllLines(Path.Combine("labels", FileName), rows);
        }
```

