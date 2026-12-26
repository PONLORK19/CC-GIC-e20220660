# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** KEO CHANPONLORK
- **Student ID:** e20220660
- **Learner Lab user name:** voclabs/user5806471=KEO_CHANPONLORK_2
- **Date completed:** 26 December 2026

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. **`Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?**

   The primary key of the table is made of two attributes: the partition key `Name` and the sort key `Color`. Only the combination must be unique. `Apple + Red` and `Apple + Green` are different keys, so they are different items.

2. **Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.**

   The client uses GET because it is reading data from my API. Behind it, API Gateway calls the DynamoDB API, which only accepts POST requests for all its actions, including `GetItem`. The table name and key are sent as JSON in the body of that POST.

3. **What does a mapping template do? Use your GET template as the example: where does each value come from?**

   It changes the request into the format the backend needs. In my GET template, `TableName` is the fixed value `Fruits`. `$input.params('name')` comes from the path, for example `Apple` in `/fruit/Apple`. `$input.params('color')` comes from the query string, for example `Red` in `?color=Red`. The result is the JSON that `GetItem` expects.

4. **What happened when you called `GET /fruit/Apple` without the `color` parameter? Why?**

   No fruit was returned. The answer was a DynamoDB `ValidationException`: "The AttributeValue for a key attribute cannot contain an empty string value. Key: Color". API Gateway did not stop the request, because marking `color` as Required does nothing unless a request validator is turned on. The template then sent an empty `Color`, and DynamoDB refused it because `Color` is part of the key. The HTTP status was still 200, because the integration returns 200 for every response.

5. **This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.**

   Advantage: there is less to pay for and maintain, and no function code or Lambda start-up delay. Limit: only simple changes are possible in mapping templates, so complex rules, checks or calls to several services still need Lambda.

## Clean up

- [ ] `FruitsAPI` deleted.
- [ ] `Fruits` table deleted.
