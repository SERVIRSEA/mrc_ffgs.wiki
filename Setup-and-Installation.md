# Technologies Used
### Backend
* Django
* Django REST Framework

### Frontend
* Bootstrap (UI/UX)
* Font-awesome (Icon)

## Installation
## Prerequisites
* Python >= 3.10
* Django >= 5.0.1
* python3-venv
* Django REST Framework
* Bootstrap >= 5.1.3
* components-font-awesome >= 5.15.4

### Steps

1. **Clone the Repository**  
   Clone the project from GitHub to your local machine:
   ```bash
   git clone https://github.com/SERVIRSEA/mrc_ffgs.git
 

2. **Create a Virtual Environment**
   ```bash
   python3 -m venv ffgs_env

3. **Activate the Virtual Environment**
   ```bash
   source ffgs_env/bin/activate (For Linux Ubuntu)
   ffgs_env\scripts\activate (For Windows)

4. **Install dependencies from requirements.txt**
   ```bash
   pip install -r requirements.txt
   ***Note: If you face any issues related to the version, you can use the conda environment instead of the Python virtual environment to 
   avoid version conflicts.

5. **Configure settings file** 
   
   Create a settings.py at mrc_ffgs/ffgs/ and add configuration to the settings file. You can follow the example settings.py file which 
   comes as a default when installing Django from scratch.

6. **Create PostgreSQL database**

   Create a PostgreSQL database for the Django backend and add the database credentials in the settings.py file if you want to use 
   PostgreSQL else if you want to use the default SQL skip this step.
   ***Note: If you don't have PostgreSQL installed, you can follow the official documents to install PostgreSQL - 
   https://www.postgresql.org/download/. 

7. **Install Bootstrap and Font Awesome**
   ```bash
   bower install . 
   ```
   **Note:** Before installing, ensure you have installed node js and bower. If you don't have one, you can follow [nvm] 
   (https://github.com/nvm-sh/nvm) to install node js on your machine, and after installing node js, run this command `npm install -g bower` 
   to install the bower.

8. **Run development server**
   ```bash
   # change dir 
   cd mrc_ffgs
   python3 manage.py makemigrations
   python3 manage.py migrate
   python manage.py runserver
  ```