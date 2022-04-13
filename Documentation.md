
***

# Import Dataset

`OCARPDataset(x, y)`

### Description
Imports the images and corresponding label paths and saves them on disk as an OCARPDataset object.

### Parameters
**x**: String - Images folder path<br>
**y**: String - Labels folder path

### Returns
Reads the file paths of images and labels into Numpy arrays and returns them.

***

# Extract Objects

`ocarpExtractObjects(hexArray, objectPixelMinimumCount)`

### Description
Extracts objects and corresponding label annotations.

### Parameters

**hexArray** : String List - A list of strings of the hex codes of the classes, where the first hex code should be the object to be extracted<br>
**objectPixelMinimumCount** : Integer - Minimum amount of pixels an object should possess

### Returns
Two lists, first containing the extracted objects and the second containing the corresponding label annotations.

***

# Real-time paste objects

`OCARPDataloder(dataset, isOcarp, hexArray, batch_size = batch_size, shuffle = shuffle, grabCuttedImageList = grabCuttedImageList, transMaskList = transMaskList, 
 isPasteAugment = isPasteAugment, isOnlyPasteOnBg = isOnlyPasteOnBg, objectPasteCount = objectPasteCount)`

### Description
Creates a custom datagenerator object which creates augmented images and masks by pasting the extracted objects on top of original images. The augmented images and masks can be created in real-time by indexing the created OCARPDataloder object.

### Parameters
**dataset** : OCARPDataset Object - Dataset object created using the dOCARPDataset class<br>
**isOcarp** : Boolean - Whether the pasting process should be done on the dataset<br>
**hexArray** : String List - An array of three hex codes containing the three pixel classes<br>
**batch_size** : Integer - Size of a batch of images<br>
**shuffle** : Boolean - Whether to shuffle the data in batches<br>
**grabCuttedImageList** : Numpy Array - images of the extracted objects<br>
**transMaskList** : Numpy Array - Masks of the extracted objects<br>
**isPasteAugment** : Boolean - Whether to augment (Rotated randomly -90,180, 90 degrees and/or flipped horizontally) the object while pasting<br>
**isOnlyPasteOnBg**: Boolean - Whether to only paste on the background (soil)<br>
**objectPasteCount** : Integer - Number of extracted objects to be pasted in the image<br>

### Returns
Two lists, first containing the augmented images and the second containing the corresponding label annotations of the given batch size.

***





