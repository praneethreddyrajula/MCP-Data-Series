<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Data Engineering with Postgres & Docker MCP

**Project Link:** [View Project](http://learn.nextwork.org/projects/mcp-data-engineer1)

**Author:** Praneeth Reddy  
**Email:** praneethreddy7733@gmail.com

---

![Image](http://learn.nextwork.org/cheerful_navy_timid_cranberry/uploads/mcp-data-engineer1_er-diagram-screenshot)

---

## Introducing Today's Project!

In this project, I'm going to use PostgreSQL and Docker to users can control using natural language in Cursor to query and visualize Data. PostgreSQL is a RDMS Database engine that holds and manages data your.  Docker is used to provide an isolated environment bu using the PostgresSQL image to run the PostgreSQL container.

### Key tools and concepts

The key tools I used include cursor, docker desktop, docker mcp and postgres mcp. Key concepts I learnt include what is a container, image, what is MCP and what is a databse and what is schema and how can we connect and do what we want by connecting to the services using MCP in cursor.

### Challenges and wins

This project took me approximately 2 hours. The most challenging part was to install the uv python package manager. It was most rewarding to see the analysis that we can do with naturla language leveraging the power of llm's and MCP. With the skills I learnt, I want to build a full blown data analytics platform which can help business owners and managers, without depending much on the BI engineers for basic analyis.

### Why I did this project

I did this project today to learn how to use MCP, and leverage it's use to perform various actions and analytics in a database. Another database skill I want to learn is related to implementing the simlar thing in data engineering to get more robust data pipelines.

---

## Setting Up Docker and UV

In this step, I'm setting up my development environment by installing Docker Desktop and uv. Docker Desktop will help me in running the images of Postgres in an isolated environment called container with all its dependencies. uv is a fast Python package manager and is essentially a tool that helps you install manage and update software libraries. uv installs dependencies like the docker and postgres MCP servers. and initializes projects.

![Image](http://learn.nextwork.org/cheerful_navy_timid_cranberry/uploads/mcp-data-engineer1_8h9i0j1k)

### What's Docker and why containers?

We are using a Docker container to run the Postgres image in an isolated environment with all its dependencies. This is important because this provides consistent environment evrytime, Isolation, portability and efficiently manage resources.

### Verifying installations

The tools I set up in my environment were Docker desktop and the uv. I confirmed they were installed correctly by running the commands docker --version and uv --version which they gave the version number signaling the correct installation of the tools

---

## Connecting MCP Servers

In this step, I'm going to install MCP servers which are programs that allows AI models like one in cursor to connect to and interact with external tools and services .Without MCPs, Cursor can only read and edit files. With MCPs, Cursor can create and control docker containers, execute SQL queries on databases and manage infrastructure through natural language.

### Python project setup

The command uv init set up a Python project because the docker MCP and Postgres MCP are themselves small Python programs. These programs require a Python environment to run. The files created include pyproject.toml which tracks the projects dependencies, .gitignore which specifies files and directories should be ignored by git, README.md for project documentation, and main.py which is an example python script.

### Installing Docker MCP

![Image](http://learn.nextwork.org/cheerful_navy_timid_cranberry/uploads/mcp-data-engineer1_mcp-config-screenshot)

---

## Building My Database

In this step, I'm going to use the Docker MCP to talk to Docker to start,stop and manage the Postgres container and the PostgreSQL MCP to talk to the Postgres Database inside the docker container to run SQL queries and manage schemas and users.

![Image](http://learn.nextwork.org/cheerful_navy_timid_cranberry/uploads/mcp-data-engineer1_postgres-container-screenshot)

### Database security

Every PostgreSQL database comes with a default superuser which is typically named postgres. This user has the highest level of privileges and can perform any operation within the database system. I created an application user to interact with the database operations within the project. This is security best practice because this separating the the user from superuser, by limiting the actions that users can perform.

### Loading demo data

I loaded demo data by running the command "Get-Content demo_data.sql | docker exec -i pg-local psql -U app -d demo
" which executes the sql statements in the demo_data.sql.  The data contains 4 tables, 2000 custoemrs, 1000 products, 10000 orders, 30000+ order items.

### Verifying and visualizing the database

I verified my database by asking Cursor to list all the tbales in the database schema. The Mermaid ER diagram shows tables as rectangle boxes. Each box corresponds to a table in db, columns as lists inside the boxes each column represents a specific piece of data stored in the table, and relationships as lines connescting the boxes. These lines indicate how data in one table relates to other.

![Image](http://learn.nextwork.org/cheerful_navy_timid_cranberry/uploads/mcp-data-engineer1_er-diagram-screenshot)

---

## Performance Audit

I'm going to perform a database performance audit which analyzes how efficiently the database processes queries.Database administrators care about this because slow queries in production can increase cost and use more resources which will increase cloud bill. This optimization helps by cost efficience, and better resource utilization, user experience and scalability.

### Audit findings

Cursor's audit analyzed all the table in the database by running EXPLAIN ANALYZE which shows the query plan for a SQL statement. It found bottlenecks in the tables mising indexes , sequential scans on large tables.The recommendations included adding indexes which doesn't have the indexes

![Image](http://learn.nextwork.org/cheerful_navy_timid_cranberry/uploads/mcp-data-engineer1_performance-screenshot)

### Performance gains

I implemented optimization of the database to improve performance by creating indexes. After creating the index, performance improved by 99% by examining fewer rows, 93 % fewer buffer reads and 2-3X faster execution.The execution plan changed from sequential scan to index scan which means much lower cost estimate, the bigger the performance gain.

---

---
