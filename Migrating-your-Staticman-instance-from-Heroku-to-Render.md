# Migrating your Staticman instance from Heroku to Render


Starting November 28, 2022, Heroku will [stop offering free product plans](https://blog.heroku.com/next-chapter), which means that all free dynos and data services will be shut down. This short guide explains how to migrate your own Staticman instance from Heroku to Render.

> note: <br>This tutorial assumes that you have intially deployed your Staticman instance by following the instructions on the [Staticman's official website](https://staticman.net/docs/getting-started.html).   

1. Sign up to Render. This process involves clicking on a verification link to confirm your email address. 

![Render Signup](https://user-images.githubusercontent.com/54706993/204108725-ed541ea5-c5bf-49f5-b04d-2ad8a91122c9.png)

2. In the dashboard, go to **Web Services**. Next, click on **New Web Service**.

![Web Services in Render](https://user-images.githubusercontent.com/54706993/204108979-107841bc-693c-4c2d-8b36-42420814e63f.png)

3. In the window that opens, Render will ask you to connect your Render account to GitHub or GitLab to begin using your existing repos for new services.

![Connect to our Staticman fork on Github](https://user-images.githubusercontent.com/54706993/204109164-167e10d1-f4b1-4367-b613-47afa945b1c7.png)

4. Click on **Connect GitHub**. Next, authorize Render to verify your GitHub identity by clicking on the button **Authorize Render**.

![Authorize Render to access GitHub](https://user-images.githubusercontent.com/54706993/204109572-b5bf1f38-5218-4719-a919-8d48759c6637.png)

5. You will now be asked to install Render on your GitHub account. Next, select your GitHub profile's name.

6. Under **Install on your personal account xxxx**, select the option **Only select repositories**, then choose your own fork of the Staticman repo.

> Note: Make sure you are using the master branch of the staticman repo.

![Selecting the Staticman Repo](https://user-images.githubusercontent.com/54706993/204109741-2021c566-1efa-4a0c-9cba-be993652c2d1.png)

7. Click on **Install** at the bottom of the page.

8. Enter your password again to confirm access to GitHub. You will then be redirected to Render's Dashboard.

9. Go to **Web Services** > **New Web Service**.

10. In the page that opens, click on the button **Connect** besides your Staticman instance under **Connect a repository**.

![Create a new Web Service on Render](https://user-images.githubusercontent.com/54706993/204110001-43ba2a31-0c12-4b56-a197-65c73e9f7c0c.png)

11. In the **Name** field, enter a unique name for your web service.

12. Select your region from the dropdown menu, **master** as a branch from the next dropdown menu, and **Node** as an environment.

13. Select your plan type. The default is **Free**.

14. Click on **Advanced** at the bottom of the page. Next, click on **Add Environment Variable**. Here, we will be using the same variables that we have previously configured under Heroku (e.g., *Git Authentication Key* and *RSA Private Key*). 

![Adding environment variables](https://user-images.githubusercontent.com/54706993/204110158-99cb33dc-3a69-4ca1-9f16-8750b3602caa.png)

15. Scroll down to the bottom of the page, then click on **Create Web Service**.

Render will deploy your instance as a web service and a corresponding entry will then appear on the dashboard.

16. Adjust your webhook URL on GitHub **{STATICMAN_BASE_URL}/v1/webhook** to point to your new instance on Render (e.g. `https://yourstaticmaninstance.onrender.com/v1/webhook`).

17. Change the URL you're pointing to for the POST requests in your form (`<form method="POST" action="https://yourstaticmaninstance.onrender.com/v3/entry/github/youraccount/staticman/gh-pages/comments">`)

Congratulations! 🎉 You should now be getting comments submitted on your page through Staticman's API.

