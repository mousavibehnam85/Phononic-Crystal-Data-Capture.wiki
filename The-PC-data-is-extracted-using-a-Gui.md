# mouse clicks will determine the coordination of each point of each researcher's PC result all sketched in one graph

    #The data graph is gotten from a review paper: "Review of thermal transport in phononic crystals
    Masahiro Nomura, Roman Anufriev, Zhongwei Zhang, Jeremie Maire, Yangyu Guo, Ryoto Yanagisawa, Sebastian Volz"

     from PyQt5.QtWidgets import QApplication, QLabel, QMainWindow, QVBoxLayout, QWidget, QPushButton, QMessageBox, QInputDialog
     from PyQt5.QtGui import QPixmap
     from PyQt5.QtCore import Qt
     import sys
     import os
     import numpy as np

     coordinate_list = []  # List to store the coordinates
     a_value = ""
     h_value = ""

     # Define functions to convert between logarithmic and pixel values
     def pixel_to_log(x, y, width, height):
     log_x = x/1200 * (np.log10(600) - np.log10(6)) + np.log10(6)  # Convert x pixel to log
     log_y = y/800 * np.log10(100)  # Convert y pixel to log
     return log_x, log_y

    def log_to_pixel(log_x, log_y, width, height):
    x = 10**(log_x) # Convert log back to x pixel
    y = 10**(log_y) # Convert log back to y pixel
    return x, y

    def on_click(event):
    x, y = event.x(), label.height() - event.y()
    print(f"Clicked at (X: {x}, Y: {y})")
    # Convert pixel coordinates to logarithmic values
    log_x, log_y = pixel_to_log(x, y, label.width(), label.height())
    print(f"Clicked at (Log_X: {log_x:.2f}, Log_Y: {log_y:.2f})")
    coordinate_list.append((log_x, log_y))

    def save_coordinates():
    global a_value, h_value
    if coordinate_list:
        a_value, a_ok = QInputDialog.getText(window, "Enter 'a'", "Enter the value of 'a':")
        if a_ok:
            h_value, h_ok = QInputDialog.getText(window, "Enter 'h'", f"Enter the value of 'h' for a={a_value}:")
            if h_ok:
                # Increment the file number
                file_number = len([name for name in os.listdir('.') if os.path.isfile(name) and 'data' in name]) + 1
                filename = f"data({file_number}).csv"
                
                # Delete previous data file if exists
                if os.path.exists(filename):
                    os.remove(filename)

                # Write coordinates to the CSV file in 10^x and 10^y format
                with open(filename, 'w') as file:
                    file.write(f"h={h_value},a={a_value}\n")
                    for coordinates in coordinate_list:
                        log_x, log_y = coordinates
                        x, y = (log_x), (log_y)  # Convert to log for 10^x and 10^y
                        file.write(f"{10**x},{10**y}\n")
                print(f"Coordinates saved to {filename}")
                coordinate_list.clear()
    else:
        QMessageBox.warning(window, "No Coordinates", "No coordinates to save.")

    def finish_application():
    sys.exit()

    def main():
    global window
    app = QApplication(sys.argv)
    window = QMainWindow()
    window.setWindowTitle("Click on the Image")

    # Load the image
    image_path = 'your_image_Cropped.png'  # Replace with the path to your image file
    pixmap = QPixmap(image_path)
    pixmap = pixmap.scaled(1200, 800)  # Resize the image to fit max X and Y axis

    # Create a label to display the image
    global label
    label = QLabel()
    label.setPixmap(pixmap)
    label.setAlignment(Qt.AlignTop)
    label.mousePressEvent = on_click

    # Create Save and Finish buttons
    save_button = QPushButton("Save")
    finish_button = QPushButton("Finish")

    # Connecting button actions to functions
    save_button.clicked.connect(save_coordinates)
    finish_button.clicked.connect(finish_application)

    # Layout for buttons and image label
    layout = QVBoxLayout()
    layout.addWidget(label)
    layout.addWidget(save_button)
    layout.addWidget(finish_button)

    # Create a central widget and set layout
    central_widget = QWidget()
    central_widget.setLayout(layout)

    # Set the central widget of the window
    window.setCentralWidget(central_widget)

    # Show the Widget
    window.show()
    sys.exit(app.exec_())

    if __name__ == '__main__':
    main()   