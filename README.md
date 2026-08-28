# mini-rag0

mini-RAG

## Requirements

You will need Python 3.8 or later.

### Install Miniconda

1. Download Miniconda from [link]
2. Create environment:
   `conda create -n <env_name> python=3.8`
3. Activate environment:
   `conda activate <env_name>`

### (Optional) Setup you command line interface for better readability

```bash
export PS1="\[\033[01;32m\]\u@\h:\w\n\[\033[00m\]\$ "

## Installation

### Install the required packages

```bash
$ pip install -r requirements.txt
```
###setup the environment variables  
```bash
$ cp .env.example .env
```
Set your environment variables in the `.env` file. Like `OPENAI_API_KEY` value.

##Run the FastAPI server
```bash
$uvicorn main:app --reload --host 0.0.0.0 --port 5000
```
##POSTMAN Collection
💡
Download the POSTMAN collection from /assets/mini-rag-app.postman_collection.json