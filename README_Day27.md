# Day 27 – AWS Lambda Service

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## Introduction

AWS Lambda is a **serverless computing service** provided by Amazon Web Services (AWS). It allows us to run code without provisioning or managing servers such as EC2 instances. We upload our code, configure the function, and AWS Lambda executes it when it is invoked.

**Idempotency** means that performing the same operation multiple times produces the same result.

## Steps to Create and Test an AWS Lambda Function

### Step 1: Open AWS Lambda
Open the AWS Management Console, search for **Lambda**, and select the Lambda service.

![Open AWS Lambda](Day27_files/image001.png)

### Step 2: Create a function
Click **Create function**.

![Create function](Day27_files/image002.png)

### Step 3: Configure the function
Select **Author from scratch**, enter `demo-lambda` as the function name, and keep the AWS-managed runtime option.

![Configure function](Day27_files/image003.png)

### Step 4: Select the runtime
Choose **Python 3.15** as the runtime.

![Select Python runtime](Day27_files/image004.png)

### Step 5: Open additional settings
Click **Additional settings**.

![Additional settings](Day27_files/image005.png)

### Step 6: Create the function
Click **Create function** and wait for AWS Lambda to create it.

![Create Lambda function](Day27_files/image006.png)

### Step 7: Add the code
In the **Code source** section, add a print statement to display `hello!!`.

![Add Lambda code](Day27_files/image007.png)

### Step 8: Deploy the code
Click **Deploy** to save and deploy the code.

![Deploy code](Day27_files/image008.png)

### Step 9: Wait for the update
Wait until the function update is successful.

![Function update](Day27_files/image009.png)

### Step 10: Open the Test tab
After the update is successful, click the **Test** tab.

![Test tab](Day27_files/image010.png)

### Step 11: Create a test event
Select **Create new event** and enter `demo-test` as the event name.

![Create test event](Day27_files/image011.png)

### Step 12: Configure the test event
Keep event sharing set to **Private** and review the Event JSON.

![Test event settings](Day27_files/image012.png)

### Step 13: Save the event
Click **Save**.

![Save test event](Day27_files/image013.png)

### Step 14: Run the test
Click **Test** to invoke the Lambda function.

![Run Lambda test](Day27_files/image014.png)

### Step 15: Check the execution
Confirm that the execution succeeded, then click **Details**.

![Execution details](Day27_files/image015.png)

### Step 16: Check the response
The response shows status code **200** and the message `Hello from Lambda!`.

![Lambda response](Day27_files/image016.png)

### Step 17: Check the log output
In **Log output**, verify that `hello!!` is printed.

![Lambda log output](Day27_files/image017.png)

### Step 18: Open Configuration
Click the **Configuration** tab.

![Configuration tab](Day27_files/image018.png)

### Step 19: Open Function URL settings
Select **Function URL** and click **Edit**.

![Function URL settings](Day27_files/image019.png)

### Step 20: Configure authentication
Select **NONE** as the authentication type. This makes the Function URL publicly accessible, so anyone with the URL may invoke the function. Use this setting only when public access is intended.

![Set authentication type](Day27_files/image020.png)

### Step 21: Save the settings
Click **Save**.

![Save Function URL settings](Day27_files/image021.png)

### Step 22: Copy the Function URL
Copy the generated Function URL.

![Copy Function URL](Day27_files/image022.png)

### Step 23: Test the Function URL
Paste the Function URL into a browser and check that the output is:

```text
Hello from Lambda!
```

![Test Function URL in browser](Day27_files/image023.png)

## Result

The AWS Lambda function `demo-lambda` was created using Python. The function was deployed and tested successfully. The test execution returned status code **200**, and the log output displayed `hello!!`. The Function URL was also tested in a browser.

## Conclusion

AWS Lambda makes it possible to run code without managing servers. In this exercise, a Python Lambda function was created, deployed, tested, and accessed through a Function URL.
