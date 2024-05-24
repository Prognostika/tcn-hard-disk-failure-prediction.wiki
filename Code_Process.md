# Code Process

- Last Modified: 2024-05-17
- Author: Phill Weston

## Table of Contents

- [Code Process](#code-process)
  - [Table of Contents](#table-of-contents)
  - [Main Classification Process](#main-classification-process)
  - [Perform Classification Subflowchart](#perform-classification-subflowchart)
  - [Feature Selection Subflowchart](#feature-selection-subflowchart)
  - [Enhanced Feature Selection using Genetic Algorithm](#enhanced-feature-selection-using-genetic-algorithm)
  - [Partition Dataset Subflowchart](#partition-dataset-subflowchart)
  - [Random Forest Classification Process](#random-forest-classification-process)
  - [TCN Classification Process](#tcn-classification-process)
    - [TCN Network Initialization Subflowchart](#tcn-network-initialization-subflowchart)
    - [TCN Iterative Training and Testing Process](#tcn-iterative-training-and-testing-process)
    - [TCN Training Subflowchart](#tcn-training-subflowchart)
    - [TCN Testing Subflowchart](#tcn-testing-subflowchart)
  - [LSTM Classification Process](#lstm-classification-process)
    - [LSTM Iterative Training and Testing Process](#lstm-iterative-training-and-testing-process)
    - [LSTM Training Subflowchart](#lstm-training-subflowchart)
    - [LSTM Testing Subflowchart](#lstm-testing-subflowchart)

## Main Classification Process

The main function of the code is to perform hard disk failure prediction using various classification algorithms. The process involves the following steps:

```mermaid
graph TD
    A[Start]
    B{Load Dataset}
    C[Import Data]
    D[Filter Out Bad HDs]
    E[Define RUL Piecewise]
    F[Subflowchart: <br>Feature Selection]
    G[Subflowchart: <br>Partition Dataset]
    H{Classifier Selection}
    I[RandomForest]
    J[Subflowchart: <br>TCN]
    K[Subflowchart: <br>LSTM]
    L[Feature Extraction]
    M[Reshape Data]
    N{Subflowchart: <br>Perform Classification}
    O[End]
    A --> B
    B -- Fail --> C
    C --> D
    D --> E
    E --> F
    F --> G
    B -- Success --> G
    G --> H
    H --> I
    H --> J
    H --> K
    I --> N
    J --> N
    K --> N
    N --> O
    L -- If perform_features_extraction is True --> M
    M --> N
```

## Perform Classification Subflowchart

```mermaid
graph TD
    A(Start) --> B{Input Data}
    B --> |X_train, Y_train, X_test, Y_test| C{Set Classifier}
    C --> |RandomForest| D[RandomForest Classifier]
    C --> |TCN| E[TCN Classifier]
    C --> |LSTM| F[LSTM Classifier]
    
    D --> G[Shuffle Data]
    G --> H[Create RandomForest Model]
    H --> I[Fit Model on Training Data]
    I --> J[Predict on Test Data]
    J --> K[Report Metrics for RandomForest]

    E --> L[Setup TCN with Parameters]
    L --> M[Subflowchart: <br>Train and Validate TCN]

    F --> O[Prepare Data for LSTM]
    O --> P[Create Data Loaders]
    P --> Q[Setup LSTM with Parameters]
    Q --> R[Subflowchart: <br>Train and Validate LSTM]

    K --> T(End)
    M --> T
    R --> T
```

## Feature Selection Subflowchart

The main purpose of the feature selection is to select the top 'num_features' features from the given dataframe based on statistical tests, which involves the following steps:

```mermaid
graph TD
    A[Start] --> B[Define empty lists and dictionary]
    B --> C{For each feature in df.columns}
    C -->|If 'raw' in feature| D[Perform T-test]
    D --> E[Store p-value in dictionary]
    C -->|If 'smart' not in feature| F[Concatenate feature to features list]
    E --> G[Sort dictionary by p-value]
    G --> H[Convert dictionary to DataFrame and drop NaNs]
    H --> I[Select top 'num_features' features]
    I --> J[Update df to only include selected features]
    J --> K[Append GA algorithm for enhanced feature selection]
    K --> L[End]
    F --> J
```

## Enhanced Feature Selection using Genetic Algorithm

```mermaid
graph TD
    A[SMART Dataset] --> B[Binary Encoding Chromosomes]
    B --> C[Initialize GA Parameters]
    C --> D[Population Current Generation]
    D --> E[Chromosomes Evaluation]
    E --> F[Fitness Function]
    F --> E
    E --> G{Exit Criteria}
    G -->|NO| H[Reproduction Next Generation]
    H --> D
    G -->|YES| I[Features Significance Function <br> Using t-test for determination]
    I --> J[Optimal Features]
```

## Partition Dataset Subflowchart

The main purpose of the dataset partitioning process is to partition the dataset into training and test sets, which involves the following steps:

```mermaid
graph TD
    A[Start: dataset_partitioning] --> B[Reset Index and Preprocess Data]
    B --> C{Check Windowing}
    C -- Yes --> D[Attempt to Load Pre-existing Windowed Dataset]
    D -- Success --> E[Loaded Existing Dataset]
    E --> F[Prepare Data for Modeling]
    D -- Failure --> G[Windowing Process]
    G --> F
    C -- No --> F
    F --> H{Technique Selection}
    H -- Random --> I[Random Partitioning]
    H -- HDD --> J[HDD Partitioning]
    H -- Other --> K[Other Technique]
    I --> L[Apply Sampling Techniques]
    J --> L
    K --> L
    L --> M[Final Dataset Creation]
    M --> N[Return Train and Test Sets]
```

## Random Forest Classification Process

This sequence is provided by the third-party library (sklearn), so the process is not detailed here.

## TCN Classification Process

### TCN Network Initialization Subflowchart

The main purpose of the TCN network initialization process is to initialize the neural network model and optimizer, which involves the following steps:

```mermaid
graph TD
    A["Input Layer<br>(num_inputs, history_signal)"] --> B0["Dilated Convolution Block 0"]
    B0 --> B1["Dilated Convolution Block 1"]
    B1 --> B2["Dilated Convolution Block 2"]
    B2 --> FC0["Fully Connected Layer 0"]
    FC0 --> FC1["Fully Connected Layer 1"]
    FC1 --> GFC["Final Output Layer<br>(GwayFC)"]

    subgraph B0["Dilated Convolution Block 0"]
        b0_tcn0[("Conv1d: 32 outputs<br>Kernel: 3, Dilation: 2, Padding: 2")]
        b0_bn0[("BatchNorm1d: 32 features")]
        b0_relu0[("ReLU")]
        b0_tcn1[("Conv1d: 64 outputs<br>Kernel: 3, Dilation: 2, Padding: 2")]
        b0_pool[("AvgPool1d: Kernel: 3, Stride: 2, Padding: 1")]
        b0_bn1[("BatchNorm1d: 64 features")]
        b0_relu1[("ReLU")]

        b0_tcn0 --> b0_bn0 --> b0_relu0 --> b0_tcn1 --> b0_pool --> b0_bn1 --> b0_relu1
    end

    subgraph B1["Dilated Convolution Block 1"]
        b1_tcn0[("Conv1d: 64 outputs<br>Kernel: 3, Dilation: 2, Padding: 2")]
        b1_bn0[("BatchNorm1d: 64 features")]
        b1_relu0[("ReLU")]
        b1_tcn1[("Conv1d: 128 outputs<br>Kernel: 3, Dilation: 2, Padding: 2")]
        b1_pool[("AvgPool1d: Kernel: 3, Stride: 2, Padding: 1")]
        b1_bn1[("BatchNorm1d: 128 features")]
        b1_relu1[("ReLU")]

        b1_tcn0 --> b1_bn0 --> b1_relu0 --> b1_tcn1 --> b1_pool --> b1_bn1 --> b1_relu1
    end

    subgraph B2["Dilated Convolution Block 2"]
        b2_tcn0[("Conv1d: 128 outputs<br>Kernel: 3, Dilation: 4, Padding: 4")]
        b2_bn0[("BatchNorm1d: 128 features")]
        b2_relu0[("ReLU")]
        b2_tcn1[("Conv1d: 128 outputs<br>Kernel: 3, Dilation: 4, Padding: 4")]
        b2_pool[("AvgPool1d: Kernel: 3, Stride: 2, Padding: 1")]
        b2_bn1[("BatchNorm1d: 128 features")]
        b2_relu1[("ReLU")]

        b2_tcn0 --> b2_bn0 --> b2_relu0 --> b2_tcn1 --> b2_pool --> b2_bn1 --> b2_relu1
    end

    subgraph FC0["Fully Connected Layer 0"]
        fc0[("Linear: 256 units")]
        fc0_bn[("BatchNorm1d: 256 features")]
        fc0_relu[("ReLU")]
        fc0_drop[("Dropout: 50%")]

        fc0 --> fc0_bn --> fc0_relu --> fc0_drop
    end

    subgraph FC1["Fully Connected Layer 1"]
        fc1[("Linear: 64 units")]
        fc1_bn[("BatchNorm1d: 64 features")]
        fc1_relu[("ReLU")]
        fc1_drop[("Dropout: 50%")]

        fc1 --> fc1_bn --> fc1_relu --> fc1_drop
    end

    GFC[("GwayFC: 2 outputs")]
```

### TCN Iterative Training and Testing Process

The main purpose of the iterative training process is to train and validate a neural network model, which involves the following steps:

```mermaid
graph TD
    A[Start]
    B[Initialize F1_list and counter i]
    C{Each epoch in 1 to epochs}
    D[Subflowchart: <br>Call train_TCN with current epoch]
    E[Subflowchart: <br>Call test_LSTM for validation]
    F[Store F1 score in F1_list]
    G[Increment counter i]
    H{Check if i equals 5}
    I[Reset counter i to 0, check F1_list]
    J{Check if epoch is a multiple of 20}
    K[Reduce learning rate by a factor of 10]
    L[End]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H -- Yes --> I
    I -- F1_list constant --> L
    I -- F1_list varies --> J
    J -- Yes --> K
    K --> C
    J -- No --> C
```

### TCN Training Subflowchart

The main purpose of the TCN training process is to train the model using the given training data and parameters, which involves the following steps:

```mermaid
graph TD
    Z[Start Training]
    A[Initialize train_loss, correct, predictions]
    B[Shuffle Xtrain, ytrain]
    C{For each batch in Xtrain}
    D[Prepare data, target]
    E[Check and move to GPU if CUDA available]
    F[Set gradients to zero]
    G[Forward pass]
    H[Calculate batch loss]
    I[Backward pass]
    J[Optimization step]
    K[Update predictions, correct count]
    L[Update train_loss]
    M{Check if batch_idx is a multiple of 10}
    N[Print training progress, Reset train_loss]
    O[End of batch loop]
    P[Print epoch status, Calculate F1]
    Q[End of Training]
    Z --> A --> B --> C
    C --> D --> E --> F --> G --> H --> I --> J --> K --> L --> M
    M -- Yes --> N --> C
    M -- No --> C
    C -- End of loop --> O --> P --> Q
```

### TCN Testing Subflowchart

The main purpose of the TCN testing process is to evaluate the model on the test dataset and calculate various metrics, which involves the following steps:

```mermaid
graph TD
    A[Start]
    B[Set model to evaluation mode]
    C[Initialize test_loss, correct, batchsize, <br>nbatches, predictions, and criterion]
    D{Start loop over batches}
    E[Prepare data and target]
    F[Check if CUDA is available]
    G[Move data and target to GPU]
    H[Pass data through model to get output]
    I[Calculate loss]
    J[Find predicted class]
    K[Update correct count]
    L[Store predictions]
    M[End of loop]
    N[Calculate average test_loss]
    O[Print 'T']
    P[Print test set average loss and accuracy]
    Q[Report metrics]
    R[End of Testing]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -- Yes --> G
    G --> H
    F -- No --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> D
    D -- End of loop --> M
    M --> N
    N --> O
    O --> P
    P --> Q
    Q --> R
```

## LSTM Classification Process

### LSTM Iterative Training and Testing Process

The main purpose of the iterative training process is to train and validate the LSTM network model, which involves the following steps:

```mermaid
graph TD
    A[Start]
    B[Create train dataset]
    C[Create test dataset]
    D[Initialize train loader]
    E[Initialize test loader]
    F[Begin training and validation process]
    G[Set up training environment]
    H[Initialize F1_list and counter]
    I{For each epoch in 1 to epochs}
    J[Subflowchart: <br>Call train_LSTM with current epoch]
    K[Update F1 score and training metrics]
    L[Subflowchart: <br>Call test_LSTM for validation]
    M[Store F1 score in F1_list]
    N[Increment counter i]
    O{Check if i equals 5}
    P{Check F1_list for early stopping criteria}
    Q[Adjust learning rate every 20 epochs]
    R[Reset counter i]
    S[Continue training]
    T[End training]
    U[End]
    A --> B
    A --> C
    B --> D
    C --> E
    D --> F
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> N
    N --> O
    O -- Yes --> P
    O -- No --> I
    P -- Continue --> Q
    P -- Stop --> T
    Q -- Adjusted --> R
    R --> I
    T --> U
    I -- Last Epoch --> T
```

### LSTM Training Subflowchart

The main purpose of the LSTM training process is to train the model using the given training data and parameters, which involves the following steps:

```mermaid
graph TD
    A[Start]
    B[Initialize train_loss, set model to train mode, correct, weights, <br>class_weights, predictions, ytrain, and criterion]
    C{Start loop over train_loader}
    D[Prepare sequences and labels]
    E[Set batchsize]
    F[Move sequences and labels to GPU]
    G[Set gradients of all model parameters to zero]
    H[Pass sequences through model to get output]
    I[Calculate loss]
    J[Backward pass: compute gradient of the loss <br>with respect to model parameters]
    K[Perform a single optimization step]
    L[Find predicted class]
    M[Store predictions and labels]
    N[Update correct count]
    O[Update train_loss]
    P{Check if i is a multiple of 10}
    Q[Print training progress]
    R[Reset train_loss]
    S[End of loop]
    T[Print 'T']
    U[Trim ytrain and predictions to match actual size]
    V[Calculate F1 score and other metrics]
    W[End]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> M
    M --> N
    N --> O
    O --> P
    P -- Yes --> Q
    Q --> R
    R --> C
    P -- No --> C
    C -- End of loop --> S
    S --> T
    T --> U
    U --> V
    V --> W
```

### LSTM Testing Subflowchart

The main purpose of the LSTM testing process is to evaluate the model on the test dataset and calculate various metrics, which involves the following steps:

```mermaid
graph TD
    A[Start]
    B[Set model to evaluation mode]
    C[Initialize test_loss, correct, and criterion]
    D{Start loop over test_loader}
    E[Prepare sequences and labels]
    F[Move sequences and labels to GPU]
    G[Pass sequences through model to get output]
    H[Find predicted class]
    I[Calculate loss]
    J[Update test_loss]
    K[Update correct count]
    L[Store predictions and labels]
    M[End of loop]
    N[Calculate average test_loss]
    O[Print 'T']
    P[Print test set average loss and accuracy]
    Q[Report metrics]
    R[End]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> L
    L --> D
    D -- End of loop --> M
    M --> N
    N --> O
    O --> P
    P --> Q
    Q --> R
```
