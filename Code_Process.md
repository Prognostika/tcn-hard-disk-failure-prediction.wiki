# Code Process

- Last Modified: 2024-05-31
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
    - [LSTM Network Initialization Subflowchart](#lstm-network-initialization-subflowchart)
    - [LSTM Iterative Training and Testing Process](#lstm-iterative-training-and-testing-process)
    - [LSTM Training Subflowchart](#lstm-training-subflowchart)
    - [LSTM Testing Subflowchart](#lstm-testing-subflowchart)
  - [MLP Classification Process](#mlp-classification-process)
    - [MLP Network Initialization Subflowchart](#mlp-network-initialization-subflowchart)
  - [NNet Classification Process](#nnet-classification-process)
    - [NNet Network Initialization Subflowchart](#nnet-network-initialization-subflowchart)
  - [DenseNet Classification Process](#densenet-classification-process)
    - [DenseNet Network Initialization Subflowchart](#densenet-network-initialization-subflowchart)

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
    G[Save to pickle file]
    H[Interpolate Dataset]
    I[Subflowchart: <br>Partition Dataset]
    J{Classifier Selection}
    K[RandomForest]
    L[Subflowchart: <br>TCN]
    M[Subflowchart: <br>LSTM]
    N[Feature Extraction]
    O[Reshape Data]
    P{Subflowchart: <br>Perform Classification}
    Q[End]
    A --> B
    B -- Fail --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    B -- Success --> H
    H --> I
    I --> J
    J --> K
    J --> L
    J --> M
    K --> P
    L --> P
    M --> P
    P --> Q
    N -- If perform_features_extraction is True --> O
    O --> P
```

## Perform Classification Subflowchart

```mermaid
graph TD
    A(Start) --> B{Input Data}
    B --> |X_train, Y_train, X_test, Y_test| C{Set Classifier}
    C --> |RandomForest| D[RandomForest Classifier]
    C --> |TCN| E[Subflowchart: <br>Initialize TCN Network]
    C --> |LSTM| F[Subflowchart: <br>Initialize LSTM Network]
    
    D --> G[Shuffle Data]
    G --> H[Create RandomForest Model]
    H --> I[Fit Model on Training Data]
    I --> J[Predict on Test Data]
    J --> K[Report Metrics for RandomForest]

    E --> L[Setup TCN with Parameters]
    L --> M[Subflowchart: <br>Train and Validate TCN]

    F --> O[Setup LSTM with Parameters]
    O --> P[Subflowchart: <br>Train and Validate LSTM]

    K --> T(End)
    M --> T
    P --> T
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
    D[Subflowchart: <br>Call train with current epoch]
    E[Subflowchart: <br>Call test for validation]
    F[Store F1 score in F1_list]
    G[Increment counter i]
    H{Check if i equals 5}
    I[Reset counter i to 0, check F1_list]
    J{Check if epoch is a multiple of 20}
    K[Reduce learning rate by a factor of 10]
    L[Save trained model to file]
    M[End]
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
    L --> M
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

### LSTM Network Initialization Subflowchart

The main purpose of the LSTM network initialization process is to initialize the neural network model and optimizer, which involves the following steps:

```mermaid
graph TD
    A["Input Layer<br>(input_size, sequence_length)"] --> LSTM["LSTM Layer<br>(lstm_size units)"]
    LSTM --> DO1["Dropout Layer 1<br>(dropout_prob)"]
    DO1 --> FC1["Fully Connected Layer 1<br>(fc1_size units)"]
    FC1 --> DO2["Dropout Layer 2<br>(dropout_prob)"]
    DO2 --> FC2["Fully Connected Layer 2<br>(n_classes units)"]

    subgraph LSTM["LSTM Layer"]
        lstm[("LSTM: lstm_size units")]
        lstm --> lstm_out[("Output")]
    end

    subgraph DO1["Dropout Layer 1"]
        do1[("Dropout: dropout_prob")]
        do1 --> do1_out[("Output")]
    end

    subgraph FC1["Fully Connected Layer 1"]
        fc1[("Linear: fc1_size units")]
        fc1 --> fc1_out[("ReLU Activation")]
    end

    subgraph DO2["Dropout Layer 2"]
        do2[("Dropout: dropout_prob")]
        do2 --> do2_out[("Output")]
    end

    subgraph FC2["Fully Connected Layer 2"]
        fc2[("Linear: n_classes units")]
        fc2 --> fc2_out[("Output")]
    end
```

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
    J[Subflowchart: <br>Call train with current epoch]
    K[Update F1 score and training metrics]
    L[Subflowchart: <br>Call test for validation]
    M[Store F1 score in F1_list]
    N[Increment counter i]
    O{Check if i equals 5}
    P{Check F1_list for early stopping criteria}
    Q[Adjust learning rate every 20 epochs]
    R[Reset counter i]
    S[Continue training]
    T[End training]
    U[Save trained model to file]
    V[End]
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
    U --> V
    I -- Last Epoch --> T
```

### LSTM Training Subflowchart

The main purpose of the LSTM training process is to train the model using the given training data and parameters, which involves the following steps:

```mermaid
graph TD
    A[Start]
    B[Load data from Xtrain and ytrain]
    C[Initialize train_loss, set model to train mode, correct, weights, <br>class_weights, predictions, ytrain, and criterion]
    D{Start loop over train_loader}
    E[Prepare sequences and labels]
    F[Set batchsize]
    G[Move sequences and labels to GPU]
    H[Set gradients of all model parameters to zero]
    I[Pass sequences through model to get output]
    J[Calculate loss]
    K[Backward pass: compute gradient of the loss <br>with respect to model parameters]
    L[Perform a single optimization step]
    M[Find predicted class]
    N[Store predictions and labels]
    O[Update correct count]
    P[Update train_loss]
    Q{Check if i is a multiple of 10}
    R[Print training progress]
    S[Reset train_loss]
    T[End of loop]
    U[Print 'T']
    V[Trim ytrain and predictions to match actual size]
    W[Calculate F1 score and other metrics]
    X[End]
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
    P --> Q
    Q -- Yes --> R
    R --> S
    S --> D
    Q -- No --> D
    D -- End of loop --> T
    T --> U
    U --> V
    V --> W
    W --> X
```

### LSTM Testing Subflowchart

The main purpose of the LSTM testing process is to evaluate the model on the test dataset and calculate various metrics, which involves the following steps:

```mermaid
graph TD
    A[Start]
    B[Load data from Xtest and ytest]
    C[Set model to evaluation mode]
    D[Initialize test_loss, correct, and criterion]
    E{Start loop over test_loader}
    F[Prepare sequences and labels]
    G[Move sequences and labels to GPU]
    H[Pass sequences through model to get output]
    I[Find predicted class]
    J[Calculate loss]
    K[Update test_loss]
    L[Update correct count]
    M[Store predictions and labels]
    N[End of loop]
    O[Calculate average test_loss]
    P[Print 'T']
    Q[Print test set average loss and accuracy]
    R[Report metrics]
    S[End]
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
    L --> E
    E -- End of loop --> N
    N --> O
    O --> P
    P --> Q
    Q --> R
    R --> S
```

## MLP Classification Process

### MLP Network Initialization Subflowchart

```mermaid
graph TD
    A["Input Layer<br>(input_dim)"] --> FC1["Fully Connected Layer 1<br>(hidden_dim units)"]
    FC1 --> R1["ReLU Activation 1"]
    R1 --> FC2["Fully Connected Layer 2<br>(hidden_dim units)"]
    FC2 --> R2["ReLU Activation 2"]
    R2 --> FC3["Fully Connected Layer 3<br>(2 units)"]

    subgraph FC1["Fully Connected Layer 1"]
        fc1[("Linear: hidden_dim units")]
        fc1 --> fc1_out[("Output")]
    end

    subgraph R1["ReLU Activation 1"]
        r1[("ReLU")]
        r1 --> r1_out[("Output")]
    end

    subgraph FC2["Fully Connected Layer 2"]
        fc2[("Linear: hidden_dim units")]
        fc2 --> fc2_out[("Output")]
    end

    subgraph R2["ReLU Activation 2"]
        r2[("ReLU")]
        r2 --> r2_out[("Output")]
    end

    subgraph FC3["Fully Connected Layer 3"]
        fc3[("Linear: 2 units")]
        fc3 --> fc3_out[("Output")]
    end
```

## NNet Classification Process

### NNet Network Initialization Subflowchart

```mermaid
graph TD
    A["Input Layer<br>(input_size)"] --> LSTM["LSTM Layer<br>(hidden_dim units, num_layers layers)"]
    LSTM --> DO["Dropout Layer<br>(dropout)"]
    DO --> FC["Fully Connected Layer<br>(2 units)"]

    subgraph LSTM["LSTM Layer"]
        lstm[("LSTM: hidden_dim units, num_layers layers")]
        lstm --> lstm_out[("Output")]
    end

    subgraph DO["Dropout Layer"]
        do[("Dropout: dropout")]
        do --> do_out[("Output")]
    end

    subgraph FC["Fully Connected Layer"]
        fc[("Linear: 2 units")]
        fc --> fc_out[("Output")]
    end
```

## DenseNet Classification Process

### DenseNet Network Initialization Subflowchart

```mermaid
graph TD
    A["Input Layer<br>(input_size)"] --> FC1["Fully Connected Layer 1<br>(hs1 units)"]
    FC1 --> Tanh1["Tanh Activation 1"]
    Tanh1 --> FC2["Fully Connected Layer 2<br>(hs2 units)"]
    FC2 --> Tanh2["Tanh Activation 2"]
    Tanh2 --> FC3["Fully Connected Layer 3<br>(2 units)"]

    subgraph FC1["Fully Connected Layer 1"]
        fc1[("Linear: hs1 units")]
        fc1 --> fc1_out[("Output")]
    end

    subgraph Tanh1["Tanh Activation 1"]
        tanh1[("Tanh")]
        tanh1 --> tanh1_out[("Output")]
    end

    subgraph FC2["Fully Connected Layer 2"]
        fc2[("Linear: hs2 units")]
        fc2 --> fc2_out[("Output")]
    end

    subgraph Tanh2["Tanh Activation 2"]
        tanh2[("Tanh")]
        tanh2 --> tanh2_out[("Output")]
    end

    subgraph FC3["Fully Connected Layer 3"]
        fc3[("Linear: 2 units")]
        fc3 --> fc3_out[("Output")]
    end
```
