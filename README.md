# Automated-Testing-Framework-for-Web-Based-Defect-Detection-System
I developed an automated testing framework for a Web-Based Surface Defect Detection System used for identifying manufacturing defects such as cracks and scratches using AI-based image processing.  The objective was to ensure system reliability, functional correctness, and regression stability through automation testing.
"""
Automated Testing Framework
Project: Surface Defect Detection Web App Testing
Tools: Selenium + PyTest + WebDriver Manager
Author: Priyanshu Kumar
"""

import pytest
import os
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

# ==========================
# CONFIGURATION
# ==========================

BASE_URL = "https://example.com"   # Replace with actual app URL
USERNAME = "testuser"
PASSWORD = "password123"

# ==========================
# DRIVER SETUP
# ==========================

def get_driver():
    options = webdriver.ChromeOptions()
    options.add_argument("--start-maximized")
    options.add_argument("--headless=new")  # Remove if UI needed
    options.add_argument("--disable-gpu")
    options.add_argument("--no-sandbox")

    driver = webdriver.Chrome(
        service=Service(ChromeDriverManager().install()),
        options=options
    )
    driver.implicitly_wait(10)
    return driver

# ==========================
# PAGE OBJECT MODEL
# ==========================

class LoginPage:

    def __init__(self, driver):
        self.driver = driver
        self.username_input = (By.ID, "username")
        self.password_input = (By.ID, "password")
        self.login_button = (By.ID, "loginBtn")

    def login(self, username, password):
        self.driver.find_element(*self.username_input).send_keys(username)
        self.driver.find_element(*self.password_input).send_keys(password)
        self.driver.find_element(*self.login_button).click()


class UploadPage:

    def __init__(self, driver):
        self.driver = driver
        self.upload_input = (By.ID, "imageUpload")
        self.submit_button = (By.ID, "submitBtn")
        self.result_text = (By.ID, "predictionResult")

    def upload_image(self, image_path):
        self.driver.find_element(*self.upload_input).send_keys(image_path)

    def submit(self):
        self.driver.find_element(*self.submit_button).click()

    def get_result(self):
        return self.driver.find_element(*self.result_text).text


# ==========================
# PYTEST FIXTURE
# ==========================

@pytest.fixture
def driver():
    driver = get_driver()
    yield driver
    driver.quit()

# ==========================
# TEST CASES
# ==========================

def test_valid_login(driver):
    """
    Test Case 1:
    Validate successful login functionality
    """
    driver.get(BASE_URL)

    login_page = LoginPage(driver)
    login_page.login(USERNAME, PASSWORD)

    assert "dashboard" in driver.current_url.lower()


def test_image_upload_and_prediction(driver):
    """
    Test Case 2:
    Validate image upload and AI prediction result
    """
    driver.get(BASE_URL + "/upload")

    upload_page = UploadPage(driver)

    # Ensure sample image exists in same directory
    image_path = os.path.abspath("sample.jpg")

    upload_page.upload_image(image_path)
    upload_page.submit()

    result = upload_page.get_result()

    assert "Defect" in result or "No Defect" in result
