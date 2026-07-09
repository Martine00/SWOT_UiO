# SWOT_UiO

# Setting Up the Virtual Environment

Follow these steps to create and activate a Python virtual environment with the necessary dependencies:

## 1. Create a Virtual Environment
Run the following command in your terminal to create a new virtual environment named `.venv`:
```bash
python3 -m venv .venv
```

## 2. Activate the Virtual Environment
Activate the virtual environment by running:
```bash
source .venv/bin/activate
```
> **Note for Windows Users:** Use this command instead:
> ```bash
> .\.venv\Scripts\activate
> ```

## 3. Upgrade `pip`
Ensure you have the latest version of `pip` installed:
```bash
python -m pip install --upgrade pip
```

## 4. Install Required Packages
Install the necessary dependencies listed in the `requirements.txt` file:
```bash
pip install -r requirements.txt
```

---

# Using the Virtual Environment

To use the virtual environment in the future, navigate to the folder where the `.venv` was created and activate it:

```bash
source .venv/bin/activate
```

> **Note for Windows Users:** Use this command instead:
> ```bash
> .\.venv\Scripts\activate
> ```

Once activated, your terminal will show the name of the virtual environment (e.g., `(.venv)`), indicating that the environment is active.

---

# Exiting the Virtual Environment

To deactivate the virtual environment, simply run:
```bash
deactivate
```


