# MLPRegressor used for approximating the point 

    import pandas as pd
    from sklearn.neural_network import MLPRegressor
    from sklearn.preprocessing import StandardScaler
    from sklearn.metrics import mean_squared_error

    # Load and preprocess data for training
    combined_X = []
    combined_y = []

    for i in range(1, 10):  # Load data(1).csv to data(9).csv for training
    file_name = f"data({i}).csv"
    df = pd.read_csv(file_name)
    # Assuming 'a' and 'h' are numeric values in the first row
    a_value = float(df.columns[0].split('=')[1])
    h_value = float(df.columns[1].split('=')[1])
    # Assuming 'n' is in the second column and 'ThermalConduction' in the third column
    X = df.iloc[:, 0].values.reshape(-1, 1)  # 'n' values
    y = df.iloc[:, 1].values  # Thermal conduction values
    combined_X.extend(X)
    combined_y.extend(y)

    # Train your model using combined data
    scaler = StandardScaler()
    X_combined_scaled = scaler.fit_transform(combined_X)
    regressor = MLPRegressor(hidden_layer_sizes=(100,15,35), activation='relu', solver='adam', max_iter=50000)

    regressor.fit(X_combined_scaled, combined_y)



    # Test data(10).csv to data(12).csv
    for i in range(11, 14):
    file_name = f"data({i}).csv"
    df = pd.read_csv(file_name)
    # Assuming 'a' and 'h' are numeric values in the first row
    a_value = float(df.columns[0].split('=')[1])
    h_value = float(df.columns[1].split('=')[1])
    # Assuming 'n' is in the second column
    X_test = df.iloc[:, 0].values.reshape(-1, 1)  # 'n' values
    y_true = df.iloc[:, 1].values  # Actual Thermal conduction values if available
    # Using the model trained on combined data to predict thermal conduction
    X_test_scaled = scaler.transform(X_test)
    thermal_conduction_prediction = regressor.predict(X_test_scaled)
    print(f"Estimated Thermal Conduction for {file_name}: {thermal_conduction_prediction}")
    # Calculate Mean Squared Error if actual values are available
    if y_true is not None:
        mse = mean_squared_error(y_true, thermal_conduction_prediction)
        print(f"Mean Squared Error for {file_name}: {mse}")

# Since the error for regressor is high, another approach is chosen

<img width="1145" alt="Regressor" src="https://github.com/mousavibehnam85/Phononic-Crystal-Data-Capture/assets/154640858/0cf9b622-ed46-42c3-838c-2e5f2be09e12">
