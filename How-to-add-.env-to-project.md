# add .env to project

We put all our important keys and some data to env file.

Ask @Anton Kupreychik or @Andrii L to get this file.

You need to download this file and add to current project

You have some different ways to working with environment parameters in project. Several of them are described below:

- EnvFiles plugin for IntelliJ Idea
    
    <aside>
    🔴 **No way to commit this file!**
    
    </aside>
    
    ![Untitled](Untitled%201.png)
    
    - Env file format
        
        [https://hexdocs.pm/dotenvy/dotenv-file-format.html](https://hexdocs.pm/dotenvy/dotenv-file-format.html)
        
        <aside>
        ✅ Do not use spaces and quotes in the variable name
        
        </aside>
        
        ![Untitled](Untitled%202.png)
        
    
    And if you want to start project with our keys u need:
    
    1. Install plugin EnvFiles to Idea ([https://plugins.jetbrains.com/plugin/7861-envfile](https://plugins.jetbrains.com/plugin/7861-envfile))
    2. Tick here
    
    ![Run:Debug Configurations 2022-09-30 01-40-31.png](RunDebug_Configurations_2022-09-30_01-40-31.png)
    
    1. Add path to u file
    2. And try to run project
    
    ![Untitled](Untitled%203.png)
    
    Result:
    
    ![Untitled](Untitled%204.png)
    
    And 
    
    ![Untitled](Untitled%205.png)
    
    ### Add new variables
    
    If you need add new variables to file - do it and send new file to @Anton Kupreychik @Andrii L 
    
- Add environments to environment variables list
    1. Enable environment in run configuration
        
        ![Untitled](Untitled%206.png)
        
    2. Add variables from env file to a variables list as a string separated by semicolon (;)
    3. Profit

**Link to test bot -[https://t.me/TestMentorHelperBot](https://t.me/TestMentorHelperBot)**

**Link to production bot - [https://t.me/MentorHelperBot](https://t.me/MentorHelperBot)**