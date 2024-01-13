import pandas as pd
import numpy as np
import tensorflow as tf

# Initialize empty arrays for combined data
combined_X = np.array([])
combined_y = np.array([])
combined_h = np.array([])
combined_a = np.array([])

# Loop through data files to extract and combine the data
for i in range(1, 10):
    file_name = f"data({i}).csv"
    df = pd.read_csv(file_name)

    # Extract 'a' and 'h' values from the file
    a_value = float(df.columns[0].split('=')[1])
    h_value = float(df.columns[1].split('=')[1])

    # Extract 'X' and 'y' values
    X = df.iloc[1:, 0].values.astype(float)
    y = df.iloc[1:, 1].values.astype(float)

    # Update 'a' and 'h' arrays to match the number of 'X' and 'y' rows
    h_values = np.full((len(X), 1), h_value)
    a_values = np.full((len(X), 1), a_value)

    # Combine 'X', 'y', 'h', and 'a' arrays
    if combined_X.size == 0:
        combined_X = X
        combined_y = y
        combined_h = h_values
        combined_a = a_values
    else:
        combined_X = np.concatenate((combined_X, X))
        combined_y = np.concatenate((combined_y, y))
        combined_h = np.concatenate((combined_h, h_values))
        combined_a = np.concatenate((combined_a, a_values))

     # Reshape 'X' and 'y' arrays
     combined_X = combined_X.reshape(-1, 1)
     combined_y = combined_y.reshape(-1, 1)

     # Concatenate 'X', 'y', 'h', and 'a' arrays to form the unified dataset
     unified_data = np.concatenate((combined_X, combined_y, combined_h, combined_a), axis=1)

     # Display the shape of the unified dataset
     print(f"Shape of unified dataset: {unified_data.shape}")


     # Split the unified data into features (X) and labels (y)
     X = unified_data[:, [0,2,3]]  # Feature: First column as 'X'
     y = unified_data[:, 1]  # Label: Second column as 'y'


     # Define and compile the neural network model using Keras
   model = tf.keras.Sequential([
    tf.keras.layers.Dense(16, activation='relu', input_shape=(3,)),
    tf.keras.layers.Dense(64, activation='selu'),
     #    tf.keras.layers.Conv1D(32, 3, activation='relu'),  # Conv1D layer inserted here
    tf.keras.layers.Flatten(),    
    tf.keras.layers.Dense(64, activation='relu'),
    tf.keras.layers.Dense(1)  # Output layer for 'y'
   ])

     model.compile(optimizer='adam', loss='mse', metrics=['mae'])

     # Train the model
     model.fit(X, y, epochs=500, batch_size=3, verbose=1)


    # The code runs successfully

<img width="1201" alt="TensroFlow" src="https://github.com/mousavibehnam85/Phononic-Crystal-Data-Capture/assets/154640858/bc3f504c-52ce-442f-93b2-b95e228e794f">
