# User Manual


## Table of contents

- <a href="#about">The T3 Stack</a>
- <a href="#getting-started">Getting Started</a>
- <a href="#using-app">Using the App</a>

<h2 id="about">The T3 Stack</h2>

The _"T3 Stack"_ is a web development stack made by [Theo](https://twitter.com/t3dotgg) focused on **simplicity**, **modularity**, and **full-stack typesafety**. It consists of:

- [Next.js](https://nextjs.org)
- [tRPC](https://trpc.io)
- [Tailwind CSS](https://tailwindcss.com)
- [TypeScript](https://typescriptlang.org)
- [Prisma](https://prisma.io)
- [NextAuth.js](https://next-auth.js.org)


<h2 id="getting-started">Getting Started</h2>

This user manual will focus on using the Node Package Manager using **npm** and **npx**, but substitutes such as **yarn** are also possible.

**1.**  To start, clone the current repository onto your local device or whichever device you wish to run this application under.

### git

```bash
git clone https://github.com/omerdemirkan/cs-130-project
```

**2.** Change to the **web** directory and download the required packages and dependencies.

### npm

```bash
npm install
```

**3.** Updating your environment variables.

In your local repository under **web**, you will see a file **'.env.example'**. Rename the file to **'env'**. To setup
your environment variables, please visit the [GitHub Developer webiste](https://github.com/settings/applications/new) to get these details.
The following is a sample form:

![image](https://user-images.githubusercontent.com/78317450/225576522-c86a2af0-53eb-423c-9d7e-d1870ec828bc.png)

After completing the form, you will be navigated to the application where you see your Client ID as well as being able to generate your Client secrets.
Note each down and in your **'.env'** file, add the following fields into your file with their respective values:

![image](https://user-images.githubusercontent.com/78317450/225556048-5665c0ef-0b04-4d6f-b99c-b74ef30c0aff.png)

You may delete the Discord fields as they are unnecessary for this deployment.

**4.** Updating your database via Prisma.
Under **web**, navigate to the **prisma** directory and push the Prisma schema state to the database.

### npx

```bash
npx prisma db push
```

**5.** We have successfully setup the local environment and can start working
with the visualizing tool by compiling the assets. Navigate back up to your **web** directory.

```bash
npm run dev
```

<h2 id="using-app">Using the App</h2>

In the browser of your choice, visit **http://localhost:3000/** and sign in. You will be prompted
to authorize the application to work with your account. After successfully signing in, you will
be sent to the following page:


![image](https://user-images.githubusercontent.com/78317450/225577707-305784d8-d23f-4a5b-b19f-30052c8c7335.png)


### 1. Creating your dataset
In your local repository, we have provided a test dataset for you. The following tutorial will use that dataset named **'test.ttl'**.
Start by clicking on **Create new dataset** on the webpage. You will be prompted to give a name to the dataset.

![image](https://user-images.githubusercontent.com/78317450/225578154-872d9b8c-3c58-45d5-b842-3a1a7cd37aee.png)

To load our dataset, click on *Query* under the dataset name you just created:


![image](https://user-images.githubusercontent.com/78317450/225578322-448219f6-bb24-4633-af7c-68253a7fa667.png)


You will be met with an updated webpage:


![image](https://user-images.githubusercontent.com/78317450/225578403-7ee7e63d-ee52-46a4-9fa7-b9ddc2c2f785.png)


### 2. Interacting with the dataset
You will see that we have the following functionalities, **a search bar**, **Write SPARQL Query**, and **Share graph** in the query interface.
We will first load our **test.ttl** by dragging the file to the area to upload. 


![image](https://user-images.githubusercontent.com/78317450/225567865-0fcb5019-2dab-4eba-9605-bfc0359c2903.png)


Once you have uploaded the file, we can search through the dataset using the **search bar**.
Our sample input will be **200**.


![image](https://user-images.githubusercontent.com/78317450/225578671-06c2f6f2-364a-4f5f-b4b7-401acc2c8a98.png)


We see a node show up on the webpage. We can see the neighboring nodes by left-clicking on this node. This can be
done recursively until a node no loner has any neighboring nodes to be expanded. Here, we clicked on **node 200**, then
**node 124**.

You can make the visualized nodes smaller or larger with the command **Ctrl/Cmd + ScrollUp/ScrollDown**.


![image](https://user-images.githubusercontent.com/78317450/225578890-ec811b15-61a9-4198-ae1d-59d18a32b192.png)


You can also write a [SPARQL Query](https://www.w3.org/TR/rdf-sparql-query/) if you are unsure about what you want to search for.
Click on **Write SPARQL Query**, you will be met with a sliding page:


![image](https://user-images.githubusercontent.com/78317450/225579303-65925784-63a4-4169-ae79-59ff304a792d.png)


Here, you can write a custom SPARQL Query to search through the dataset. We will use the following query:


![image](https://user-images.githubusercontent.com/78317450/225579084-7c179096-30ad-4940-8c43-377b150e9d8d.png)


If you scroll down, you will see that your page has updated with a table of subjects and predicates:


![image](https://user-images.githubusercontent.com/78317450/225572839-8827e74d-81d6-48d9-b073-d0e137987ce2.png)


You can click on an entry and start expanding the node. The node will up on your webpage similar to how a node showed up using the search bar.
Like before, you can click on this node and any expanded nodes to see all the neighbors.


![image](https://user-images.githubusercontent.com/78317450/225573216-3e24921f-6cde-44d1-8792-3305f66f9fc1.png)


If we wish to remove a node from our visualizer, we can right click on the node and it will dissapear. Any relations that
existed with the deleted node will still exist, but the relations between nodes will dissapear.

### 3. Sharing the visualized graph

If we wish to share our visualized expansion of nodes, e can click on **Share Graph**.
This will copy the URL of the graph onto our clipboard. We can now share this URL with
any user by providing them with the URL.

Here is the shared [epanded graph](http://localhost:3000/dashboard/datasets/test/clfawx6kk00047kr8emj9lybn):

![image](https://user-images.githubusercontent.com/78317450/225575419-e3360f25-8fbf-4867-a6b7-31feef0b131b.png)


We can see that in the shared graph, we can move the nodes around, but cannot delete nodes or expand nodes.





