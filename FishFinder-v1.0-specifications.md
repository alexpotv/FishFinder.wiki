# FishFinder v1.0

The **first official version of FishFinder** is meant to act as a fully-working, minimal version of the application, with room for improvements in the next versions. With that said, the number of features implemented in the first version should be kept at a minimum, but they should be functional and well-tested. The architecture should allow for the application to easily be built-upon.

## Model and Dataset

### Basic Model Performance

The model should show **basic** performance for the task. It should be able to:
* Detect **many/most of the fish present in the frame**, with room for improvement of model performance in the future
* Draw bounding boxes with **some level of accuracy**

At this point, **the model in place is more of a placeholder**. When the first version is released, work can be done independently to improve the model, with the tools in place to help with performance improvement (training pipeline, automatic reporting, etc.)

### Dataset and Tracking

The dataset used for model training should be very light, and also **only a placeholder**. It should demonstrate how image and label files should be tracked using DVC, but with no attention to the number of labeled images included (for now).

## Interface and UX

### Interacting with the model

The interface should **allow for direct interaction with the model**. A user should be able to:
* See the live-stream in real-time
* Freeze a frame 
* Perform inference using the model
* Analyse the results

#### Result analysis

For each detection of a frame, the user should be able to:
* View the detection individually on the frame
* See information about the detection, such as the coordinates, the confidence score and the label

### User Experience

The interface should meet minimal user experience standards:
* Be easy to use and intuitive
* Give feedback to a user trying to complete the task of performing inference

## Architecture and deployment

The model and web interface should run separately, as micro-services of the application.

### Model Serving

The model should exist as a standalone service, inside of a container. A REST API should be put in place for interacting with the model, and it should be documented in the Wiki. For now, the API should allow:
* Passing a frame to the model
* Retrieving the coordinates of the bounding boxes, with the associated classes detected

### Web Interface

The web interface should also be deployed through a container, and run independently of the model. It should use the model’s REST API for interacting with it, and retrieving the coordinates to display to the user.

### Cloud Deployment and Orchestration

Both services are expected to be deployed to GCP, using a container orchestration service (such as Docker-Compose).

## Continuous Integration and Deployment

Upon opening a relevant pull request in the GitHub repository (i.e. a pull request with the « Model », « Dataset » and/or « CI/CD » label), a new training run should be launched automatically via GitHub actions. The training run should be done on a GPU- or Apple Metal-accelerated runner. When a training run is done:
* New model metrics and metadata should be committed to the DVC repository
* A performance report should be generated and added to the pull request, to compare with the current performance metrics

### Upon Merging to the Main Branch

When merging to the main branch (i.e. deploying a new version of the application), the latest version of the model should be deployed to the model registry (TBD). The new version of the application should be deployed to GCP.