# Interfaz en PyQt5 `(app.py)`
```python
from PyQt5.QtCore import Qt, QThread, pyqtSignal
from PyQt5.QtGui import QFont
from PyQt5.QtWidgets import (
    QApplication, QWidget, QLabel, QListWidget, QPushButton, QFileDialog, QVBoxLayout
)
import subprocess
import sys

VALID_EXTENSIONS = ("png", "jpg", "jpeg", "bmp")

class ProcessorThread(QThread):
    progress = pyqtSignal(int)
    finished = pyqtSignal(str)

    def __init__(self, files):
        super().__init__()
        self.files = files

    def run(self):
        if len(self.files) < 1:
            self.finished.emit("Selecciona al menos un archivo de imagen.")
            return

        try:
            command = [
                "mpirun",
                "-n", "2",
                "-f", "machinefile",
                "./programa",
                "55",
                *self.files
            ]
            result = subprocess.run(
                command,
                stdout=subprocess.PIPE,
                stderr=subprocess.PIPE,
                check=True,
                text=True
            )
        except subprocess.CalledProcessError as e:
            self.finished.emit(f"Error al ejecutar el programa: {e}")
            return

        self.progress.emit(100)
        self.finished.emit("Procesamiento completado.")

class ImageLabel(QLabel):
    def __init__(self):
        super().__init__()
        self.setAlignment(Qt.AlignCenter)
        self.setText('\n\n Arrastra archivos aquí \n\n')
        self.setStyleSheet('''QLabel { border: 3px dashed #aaa }''')

class MainWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.resize(500, 600)
        self.setWindowTitle("Aplicación de Procesamiento de Imágenes")

        layout = QVBoxLayout()

        self.label = QLabel("Process images")
        self.label.setAlignment(Qt.AlignCenter)
        font = QFont()
        font.setPointSize(20)
        self.label.setFont(font)
        self.label.setFixedHeight(80)

        self.photo_viewer = ImageLabel()
        self.photo_viewer.setFixedHeight(250)

        self.image_list = QListWidget()
        self.image_list.hide()

        self.open_files_button = QPushButton("Seleccionar Archivos")
        self.open_files_button.clicked.connect(self.open_files_dialog)

        self.upload_files_button = QPushButton("Enviar")
        self.upload_files_button.clicked.connect(self.start_processing)
        self.upload_files_button.setFixedHeight(40)

        layout.addWidget(self.label)
        layout.addWidget(self.photo_viewer)
        layout.addWidget(self.image_list)
        layout.addWidget(self.open_files_button)
        layout.addWidget(self.upload_files_button)

        self.setLayout(layout)
        self.selected_files = []

    def dragEnterEvent(self, event):
        if event.mimeData().hasUrls():
            event.acceptProposedAction()
        else:
            event.ignore()

    def dragMoveEvent(self, event):
        event.acceptProposedAction()

    def dropEvent(self, event):
        if event.mimeData().hasUrls():
            files = []
            for url in event.mimeData().urls():
                local_path = url.toLocalFile()
                ext = local_path.split('.')[-1].lower()
                if ext in VALID_EXTENSIONS:
                    files.append(local_path)
            self.selected_files = files
            self.image_list.clear()
            self.image_list.addItems(files)
            self.image_list.show()
            event.acceptProposedAction()
        else:
            event.ignore()

    def open_files_dialog(self):
        options = QFileDialog.Options()
        files, _ = QFileDialog.getOpenFileNames(
            self, "Selecciona Imágenes", "", "Image Files (*.png *.jpg *.jpeg *.bmp)", options=options
        )
        if files:
            self.selected_files = files
            self.image_list.clear()
            self.image_list.addItems(files)
            self.image_list.show()

    def start_processing(self):
        if not self.selected_files or len(self.selected_files) < 1:
            self.label.setText("Selecciona al menos un archivo de imagen.")
            return

        self.label.setText("Procesando archivos...")
        self.processor = ProcessorThread(self.selected_files)
        self.processor.finished.connect(self.on_finished)
        self.processor.start()

    def on_finished(self, message):
        self.label.setText(message)
        self.image_list.clear()
        self.selected_files = []

if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec_())

```

## Instrucciones para ejecutar la GUI:

### 1. Instala PyQt5
```bash
pip install PyQt5
```
### 2. Asegúrate de que el ejecutable `./programa` (compilado en C) esté en el mismo directorio que `app.py`.
### 3. Ejecuta
```bash
python app.py
```
### 4. En la interfaz podrás arrastrar o seleccionar imágenes, y luego hacer clic en “Enviar” para iniciar el procesamiento MPI.