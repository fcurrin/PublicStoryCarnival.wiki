## AWS Comprehend

AWS Comprehend is a natural language processing service that allows users to identify various information about a text, like personally identifiable information or dates or locations. We are utilizing this to identify personally identifiable information (PII) in the text that users can input.

Note: The method `detectPiiEntities` does not currently work in any other language than English.

## Logging

Originally, any user inputted text would not be logged in the agent-actions.csv file. But, we can gather different types of data from these text inputs. For example, we could identify the character users interact with the most through this logging. In gathering this data, we could also identify popular phrases people use and suggest these phrases, so that users do not have to type it every time. An important factor would be to ensure user confidentiality is maintained. To accomplish this, we use Comprehend to identify PII, so we can censor and remove it from the inputted text.

## Lambda Function

So, what we want to do is have a `censored-logging` lambda function that will identify PII within the logs that we gather, censor the PII, then store the resulting, censored data into an S3 bucket. So, every time the S3 trigger activates, on the PUT trigger, it would call this lambda function to get the file from S3. Then, we can call Comprehend to identify any PII in the text document, so that we can transform the text into a censored version. When calling `detectPiiEntities` from Comprehend, it returns a JSON formatted array with values denoting where the PII starts and ends. We can use this to iterate through the text and replace the PII with asterisks. As of right now, any data type of PII AWS Comprehend detects is censored, but we can change that by specifying the type of PII we want to censor by checking `pii\[index\].Type === piiTypeDesired` before transforming the text. A list of entity types can be found [here](https://docs.aws.amazon.com/comprehend/latest/dg/how-pii.html#how-pii-types).