1- <b>buildAndSaveClassificationModel(String sql, String optionString, String[] preprocessArray, double trainDataSizePercent, int randSeed, String descriptionKey)</b><br>Creates machine learning model and saves it to imona_weka_model table.<br><br><b>Parameters:</b><br> sql - Native query to get training dataset from Org database.<br>optionString - weka options string describes the algorithm and its parameters.<br>preprocessArray - preprocessing array<br>description - unique key description for the model.<br><b>Returns:</b><br> Instance from WekaBuildClassifierResult class.<br>
`public class WekaBuildClassifierResult {`<br>
    `private Long modelId;`<br>
    `private WekaClassifier classifier;`<br>
    `private String resultDescription;`<br>
    `private Integer resultCode;`<br>
     `//getter methods ... `
  
`}`
<br><br>
`public class WekaClassifier implements Serializable{`<br>
    `private Classifier model;`<br>
    `private weka.classifiers.Evaluation evaluation;`<br>
    `private String message;`<br>
    `private int totalNumberOfInstances;`<br>
    `private int numberOfTrainInstances;`<br>
    `private int numberOfTestInstances;`<br>
    `private int numberOfAttributes;`<br>
    `private double trainDataSizePercent;`<br>
    `private int seed;`<br>
    `private ArrayList<Attribute> attributes;`<br>
    `private Instances sampleInstances;`<br>
   `//getter methods ...`<br>
`}`
<br><br>
`------------------------------------------------------------------------------`<br>
2- <b>wekaClassifyInput(Long modelId, Object bean)</b><br>Classifies input based on already trained model.<br><br><b>Parameters:</b><br> modelId - id of the model saved in imona_weka_model table.<br>bean - represents an entity containing the input parameters in its fields.<br><b>Returns:</b><br> Double value represents the classification result.<br><br>

`------------------------------------------------------------------------------`<br>
3- <b>wekaGetDistributionForInput(Long modelId, Object bean)</b><br>Returns distribution based on already trained model.<br><br><b>Parameters:</b><br> modelId - id of the model saved in imona_weka_model table.<br>bean - represents an entity containing the input parameters in its fields.<br><b>Returns:</b><br> Double value represents the distribution result.<br><br>

`------------------------------------------------------------------------------`<br>
4- <b>wekaGetClassifier(Long modelId)</b><br>returns WekaClassifier object from imona_weka_model table.<br><br><b>Parameters:</b><br> modelId - id of model from imona_weka_model table.<br><b>Returns:</b><br> Instance of WekaClassifier class.<br><br>

`------------------------------MVEL Script Sample-------------------------`<br>

1- <b>Build your training data-set :</b> <br>
  `  var trainSetObj  = nil;`<br>
    `for(i = 0 ; i < 100 ; i = i + 1){`<br>
    `trainSetObj = entityUtils().create("train_set");`<br>
    `trainSetObj.x = Math.random();`<br>
    `trainSetObj.z = Math.random();`<br>
    `trainSetObj.y = (2 * (trainSetObj.x) + 3 * (trainSetObj.z)) - 2;`<br>
    `entityUtils().save(trainSetObj);`<br>
    `}`<br><br>

2- <b>Build you Machine-Learning Model : </b> <br>

   ` var sql = "select x, z, y from train_set";`<br>
    `var optionString =  "weka.classifiers.functions.LinearRegression -S 0 -R 1.0E-8 -num-decimal-places 8";`<br>
    `var preprocessArray = {};`<br>
    `var trainDataSizePercent = 0.66;`<br>
    `var randSeed = 0;`<br>
    `var descriptionKey = "model_key_desc"; `<br>
    `var result = aiUtils().buildAndSaveClassificationModel(sql, optionString, preprocessArray, trainDataSizePercent, randSeed, descriptionKey);`<br>
    `debugUtils().debug(result.modelId);`<br>
    `debugUtils().debug(result.classifier);`<br>
    `debugUtils().debug(result.resultDescription);`<br>
    `debugUtils().debug(result.resultCode); // 0 : false - 1 : true `<br><br>


2- <b>Classify your new input : </b> <br>
  ` var inputParams = entityUtils().create("model_input_entity");`<br>
   `inputParams.x = 5.0; `<br>
   `inputParams.z = -2.0;`<br>
   `var myClass=  aiUtils().wekaClassifyInput(Long.valueOf(1), inputParams);   `<br>
   `debugUtils().debug(myClass);`<br><br>

3- <b>Retrieve your Model object : </b> <br>
   ` var wekaClass = aiUtils().wekaGetClassifier(Long.valueOf(1));   `<br>
    `var myModel = (weka.classifiers.functions.LinearRegression)wekaClass.getModel();`<br>
    `var coefficients= wekaClass.coefficients();`<br>
    `for(c : coefficients){ `<br>
      `debugUtils().debug(c);`<br>
    `}`<br>