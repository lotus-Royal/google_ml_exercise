#install the required libraries


#import the required modules
import keras
import numpy as np

pd.options.display.max_rows = 10
pd.options.display.float_format = "{:.1f}".format

print("Ran the import statements")

#load the dataset
rice_dataset_raw = pd.read_csv("link of the dataset")
rice_dataset = rice_dataset_raw[[
       'Area',
    'Perimeter',
    'Major_Axis_Length',
    'Minor_Axis_Length',
    'Eccentricity',
    'Convex_Area',
    'Extent',
    'Class',
]]
rice_dataset.describe()


#for ans or extracting data from the dataset
print(f'the shortest grain is {rice_dataset.feature/columnofdataset.min():.1f}px long')

#exploration of the dataset
#cREATING FIVE 2D PLOTS OF THE FEATURES AGAINEST EACH OTHER,
for x_axis-data, y_axis_data in [
     ('Area', 'Eccentricity'),
    ('Convex_Area', 'Perimeter'),
    ('Major_Axis_Length', 'Minor_Axis_Length'),
    ('Perimeter', 'Extent'),
    ('Eccentricity', 'Major_Axis_Length'),
]:
px.scatter(rice_dataset,x= x_axis_data,y=y_axis_data,color='Class').show()

#visulaisation on 3d
x_axis_data ="enter a feature name here" #@param {type:"string"}
y_axis_data ="enter a feature name here"
z_axis_data ="enter a feature name"
px.scatter_3d

#normalisation of the data
feature_mean = rice_dataset.mean(numeric_only=True)
feature_std = rice_dataset.std(numeric_only=True)
numerical_features = rice_dataset.select_dtypes('number')
normalised_dataset = (
    rice_dataset[numerical_features]-feature_mean)/feature_std

#copy the class to the new dataframe
normalised_dataset['Class'] = rice_dataset['Class']

#EXAMINE SOME of the values of the normalised trainingset.Notice that most z-scored fall between -2 and +2
normalised_dataset.head()

#set the random seed
keras.util.set_random_seed(42)

#labelling of the class
normalised_dataset['Class_Bool'] = (
    # Returns true if class is Cammeo, and false if class is Osmancik
    normalised_dataset['Class'] == 'Cammeo').astype(int)
normalised_dataset.sample(10)

#splitting of the data for train,validation and test set
# Create indices at the 80th and 90th percentiles
number_samples = len(normalised_dataset)
index_80th = round(number_samples * 0.8)
index_90th = index_80th + round(number_samples * 0.1)

#Randomise order and split into train,validation and test set
shuffled_dataset = normalised_dataset.sample(frac =1, random_state =100)
train_data = shuffled_dataset.iloc[0:index_80th]
validation_data = shuffled_dataset.iloc[index_80th:index_90th]
test_data= shuffled_dataset.iloc[index_90th:]
#show
test_data.head()

#It's important to prevent the model from getting the label
#  as input during training, which is called label leakage.
#  This can be done by storing features and labels as 
# separate variables.

label_columns =['Class', 'Class_Bool']
train_features = train_data.drop(columns=label_columns)
train_labels = train_data['Class_Bool'].to_numpy()
validation_features = validation_data.drop(columns=label_columns)
validation_labels = validation_data['Class_Bool'].to_numpy()
test_features = test_data.drop(columns=label_columns)
test_labels= test_data['Class_Bool'].to_numpy()

#Train the model
input_features = [
    'Eccentricity',
    'Major_Axis_Length',
    'Area',
]

#define the function that create and train a model
def create_model(
        settings: ml_edu.experiment.ExperimentSettings,
        metrics: list(keras.metrics.Metric),      
 ) ->keras.MODEL:
    '''Create and compile a simple classificaton model.'''
    model_inputs = [
    keras.Input(name=feature, shape=(1,))
    for feature in settings.input_features
]

# Use a Concatenate layer to assemble the different inputs into a single
# tensor which will be given as input to the Dense layer.
# For example: [input_1[0][0], input_2[0][0]]

    concatenated_inputd =keras.layers.Concatenate()(model_inputs)
    model_outpur = keras.layers.Dense(
    units=1, name='dense_layer', activation=keras.activations.sigmoid)(concatenated_inputs)
    model = keras.Model(inputs=model_inputs, outputs=model_output)
# Call the compile method to transform the layers into a model that
# Keras can execute.  Notice that we're using a different loss
# function for classification than for regression.
    model.compile(
    optimizer=keras.optimizers.RMSprop(
        setting.learning_rate),
        loss=keras.losses.BinaryCrossentropy(),
        metrics = metrics,
)
    return model
 #create a function to train the model
def train_model( 
        experiment_name:str,
        model:keras.Model,
        dataset: pd.DataFrame,
        labels: np.ndarray,
        settings: ml_edu.experiment.ExperimentSettings,
        ) -> ml_edu.experiment.Experiment:
#Feed a dataset into the model to train
 features = {
    feature_name: np.array(dataset[feature_name])
    for feature_name in settings.input_features
}

 history = model.fit(
    x = features,
    y = labels,
    batch_size = settings.batch_size,
    epochs = settings.number_epochs,
)

 return ml_edu.experiment.Experiment(
    name = experiment_name,
    settings = settings,
    model = model,
    epochs = history.epoch,
    metrics_history = pd.DataFrame(history.history),
)
print('Defined the create_model and train_model functions.')



#let's define our first experiment settings.
settings = ml_edu.experiment.ExperimentSettings(
   learning_rate = 0.001,
   number_epochs = 60,
   batch_size = 100,
   classification_threshold = 0.35,
   input_features = input_features,
)

metrics = [
   keras.metrics.BinaryAccuracy(
      name='accuracy', threshold=settings.classification_threshold),
      keras.metrics.Precision(
         name='precision', thresholds=settings.classification_threshold),
         keras.metrics.Recall(
            name='recall', thresholds=settings.classification_threshold),
            keras.metrics.AUC(num_thresholds=100, name='auc'),  
]

model =create_model(settings, metrics)

experiment = train_model(
   'baseline', model, train_features, train_labels, settings
)

#plot metrics vs. epochs
ml_edu.results.plot_experiment_metrics(experiment,['accuracy', 'precision', 'recall'])
ml_edu.results.plot-experiment_metrics(experiment,['auc'])


#Evalution againest validation set
def compare_train_validation(experiment: ml_edu.experiment.Experiment, Validation_metrics: dict[str, float]):
   print('Comparing metrics between train and validation:')
   for metric, validation_value in validation_metrics.items():
      print('-----')
      print(f'Train{metric}: {experiment.get_final_metric_value(metric):.4f}')
      print(f'Validation {metric}: {validation_value:.4f}')

#Evaluate validation metrics
validation_metrics = experiment.evaluate(validation_features,validation_labels)
compare_train_validation(experiment, validaation_metrics)


#Fatures used to train the model on.
#Specify all features.
all-input_features = [
   'Eccentricity',
   'Major_Axis_Length',
   'Minor_Axis_Length',
   'Area',
  'Convex_Area',
  'Perimeter',
  'Extent',
]


#train the full-featured model and calculate metrics
settings_all_features = ml_edu.experiment.ExperimentSettings(
   learning_rate = 0.001,
   number_epochs=60,
   batch_size =100,
   classification_threshold=0.5,
   input_features= all_input_features,
)

#Modify the following definition of METRICS to generate
# not only only accuraacy and precision, but also recall:
metrics = [
   keras.metrics.BinaryAccuracy(
      name='accuracy',
      threshold=settings_all_features.classification_threshold,),
      keras.metrics.Precision(
         name='precision',
         threshold=settings_all_features.classification_threshold,
      ),
      keras.metrics.Recall(name ='recall', thresholds=settings_all_features.classification_threshold),
      keras.metrics.AUC(num_thresholds=100, name='auc'),
]

#Establish the model's topography.
model_all_features = create_model(settings_all_features, metrics)

#Train the model on the training set.
experiment_all_features = train_model(
   'all features',
   model_all_features,
   train_features,
   train_labels,
   settings_all_features,
)
#Plot metrics vs. epochs
ml_edu.results.plot_experiment_mt=etrics(
   experiment_all_features, ['accuracy', 'precision', 'recall']
)
ml_edu.results.plot_experiment_metrics(experiment_all_features,['auc'])

#evaluate full-featured model on validation split
validation_metrics_all_features = experiment_all_features.evaluate(
validation_features,
validation_labels,
)
compare_train_validation(experiment_all_features,validation_metrics_all_features)


#comparing two models
ml_edu.results.compare_experiment([experiment,experiment_all_featues],['accuracy','auc'],
validation_features,validation_labels)


