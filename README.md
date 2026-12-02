# sqldatabase in azure ( azure sql)

Azure SQL Database, a fully managed platform as a service (PaaS) database engine that handles most of the database management functions such as upgrading, patching, backups, and monitoring without user involvement.

With Azure SQL Database, you can create a highly available and high-performance data storage layer for the applications and solutions in Azure.
Azure SQL Database always runs on the latest stable version of the SQL Database Engine and patched OS.
The SQL Database Engine is the common underlying engine behind all Microsoft SQL offerings. It's an enterprise-scale, general-purpose relational database management system (RDBMS).

Azure SQL Database is a multi-model database, where you can store and work with data in multiple formats, including both relational and non-relational data such as vector, graph, JSON, XML, spatial data, and key-value pairs. You can avoid complexity of multiple platforms and languages with modern cloud applications.

The Azure SQL Database Hyperscale service tier (recommended) offers the best combination of price and performance, with no SQL license fee, and scalability up to 128 TB, including a serverless compute option.



```
CREATE TABLE :

CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50),
    EnrollmentDate DATE );

Insert a Single Row:

INSERT INTO Students (StudentID, FirstName, LastName, EnrollmentDate)
VALUES (1, 'user1', 'Sharma', '2026-12-01');

```
docker hub :
febnotechkolkata/azure-sql-email-app


container instance



# Cosmos:
 Cosmos DB account > Settings > Key

## How to install python virtual environment in ubuntu
```
     sudo apt update
     sudo apt install python3-venv
     cd /path/to/your/project
     python3 -m venv .venv
     source .venv/bin/activate

```

pip install azure-cosmos

```
from azure.cosmos import CosmosClient, PartitionKey, exceptions

### 1. Connection Configuration
ENDPOINT = "https://<your-account-name>://"
ACCOUNT_KEY = "<your-primary-or-secondary-key>"

DATABASE_NAME = "MyDatabase"
CONTAINER_NAME = "MyContainer"

def main():
    try:
        # 2. Initialize the CosmosClient with your Account Key
        client = CosmosClient(url=ENDPOINT, credential=ACCOUNT_KEY)
        print("Connected to Azure Cosmos DB successfully.")

        # 3. Create or get the database
        database = client.create_database_if_not_exists(id=DATABASE_NAME)
        print(f"Database '{DATABASE_NAME}' is ready.")

        # 4. Create or get the container (requires a partition key)
        container = database.create_container_if_not_exists(
            id=CONTAINER_NAME,
            partition_key=PartitionKey(path="/category")
        )
        print(f"Container '{CONTAINER_NAME}' is ready.")

        # 5. Create / Upsert a document
        sample_item = {
            "id": "prod-001",          # Required unique string ID
            "category": "books",       # Matches the partition key path
            "title": "Python Basics",
            "price": 19.99,
            "in_stock": True
        }
        container.upsert_item(body=sample_item)
        print(f"Inserted/Updated item: {sample_item['id']}")

        # 6. Read a single item directly (Fastest & cheapest operation)
        read_item = container.read_item(
            item="prod-001",
            partition_key="books"
        )
        print(f"Direct Read -> Title: {read_item['title']}, Price: {read_item['price']}")

        # 7. Query items using SQL syntax
        query = "SELECT * FROM c WHERE c.category = @category AND c.price < @max_price"
        parameters = [
            {"name": "@category", "value": "books"},
            {"name": "@max_price", "value": 25.00}
        ]

        items = list(container.query_items(
            query=query,
            parameters=parameters,
            enable_cross_partition_query=False
        ))

        print(f"\nQuery found {len(items)} item(s):")
        for item in items:
            print(f" - {item['id']}: {item['title']} (${item['price']})")

    except exceptions.CosmosHttpResponseError as e:
        print(f"Cosmos DB error occurred: {e.message}")
    except Exception as e:
        print(f"An unexpected error occurred: {e}")

if __name__ == "__main__":
    main()

```

Local Key Auth Setting: If you get a 401 Unauthorized or 403 Forbidden error when running this, verify that Local Authentication is enabled on your Cosmos DB account (Azure Portal > Settings > Keys > check that key-based authentication isn't disabled by policy).


