<p><strong>BoW </strong></p>
<p><strong>(Botanical Gardens Web Applications)</strong></p>
<p><strong>Technical Report</strong></p>
<p>This document is designed to outline both the Application Scope and the Requirments for BoW v1.0. Project done by:</p>
<ul>
<li>Cojocaru Lavinia-Aurora</li>
<li>Sandu Alexandra-Georgiana</li>
</ul>
<p>Revision History</p>
<table>
<tbody>
<tr>
<td>
<p>Author</p>
</td>
<td>
<p>Revision no.</p>
</td>
<td>
<p>Date</p>
</td>
</tr>
<tr>
<td>
<p>Cojocaru Lavinia, Sandu Alexandra</p>
</td>
<td>
<p>1.0</p>
</td>
<td>
<p>22.11.2016</p>
</td>
</tr>
</tbody>
</table>
<p><strong>ABSTRACT</strong></p>
<p>The BoW application is described as being a Web tool capable to manage information related to a botanical garden. The users - which can use the application both in anonymous mode or using a login via social networks - will be offered different means of consultation and data management for the exhibits. Some of the information provided could be: the popular/scientific name, the origin and the location on the territory, the main characteristics (such as: the addiction climate or soil), the manner of propagation (such as: seeds, seedling), identifying images available both locally or on other servers, period of cultivation, varieties or other related information.</p>
<p><strong>SCOPE</strong></p>
<p>The main target group of the BoW application consists in people of different ages who are eager to descover the wonders of nature. These users - which can be logged in or anonymously using the app - have the possibility to visualize and filter the content.</p>
<p>For a better understanding of the application a series of use cases will ve presented in order to define in a better way the main <strong>scope </strong>of it.</p>
<ol>
<li>Sign up</li>
<li>Sign in</li>
<li>Recover password</li>
<li>Set filter categories</li>
<li>Visualize filter results</li>
<li>Visualize the information for each of the exhibit</li>
<li>Read the Floral Zodiac</li>
<li>Search</li>
<li>View search results</li>
<li>Translate the content in different languages</li>
<li>Zoom in / Zoom out the page content</li>
</ol>
<p><strong>OBJECTIVES</strong></p>
<p>The main objectives of the entire BoW application are the following:</p>
<ul>
<li>To implement a web-based portal to efficiently present our exhibits</li>
<li>To have the possibility to share user&rsquo;s data on social networks</li>
</ul>
<p><em>Usability </em>objectives:</p>
<ul>
<li>To have an attractive and user-friendly user interface</li>
<li>To have an application whose content can be adaptive to all kind of users (users with different deficiencies, different ages users, different nationalities users)</li>
</ul>
<p><em>Capacity </em>objectives:</p>
<ul>
<li>An expected number of at least 10.000 users by the end of the year</li>
<li>An expected number of at least 3.000 authorized users by the end of the year</li>
</ul>
<p><strong>BRANDING</strong></p>
<p>The following image represents our logo:</p>
<p>The image best represents the main idea of BoW application. </p>
<p>In particular, this application incorporates the ambition to create an image of relaxation and a willingness to learn more about the environment that we are living in. Also the application desire is to direct its visitors into appreciating more the beauty of the nature, to protect it and also help it grow. It is also important to not forget that nature has a great impact on our inner senses.</p>
<p><strong>ASSUMPTION</strong></p>
<p>The essential assumptions related to BoW application are the following:</p>
<ul>
<li>The application will be free for all users</li>
<li>Any user will have the access to the application through a web browser</li>
<li>The application is a web-based one</li>
<li>The administrator will be the one who will manage all the user rights and also the content of the application</li>
</ul>
<p><strong>LOGICAL REQUIRMENTS</strong></p>
<p>In what comes next we are going to illustrate a series of diagrames which will create an overview of the use cases:</p>
<p>Nonregistered users</p>
<p>Registered users</p>
<p>System </p>
<p>The USE CASES are described below:</p>
<p>. <em>View information on Home page</em></p>
<ul>
<li>Pre-conditions: the unregistered or registered person is on the Home page</li>
<li>Post-conditions: all the articles are displayed</li>
</ul>
<ol>
<li> View main information</li>
<li> Translate the content in different language</li>
<li> Zoom in/out the page content</li>
<li> Visualize information from social media </li>
</ol>
<ul>
<li> The user can read articles about flowers</li>
</ul>
<ul>
<li> User select desired language</li>
<li> The information are translated in language selected by user </li>
</ul>
<ul>
<li> User can change the rezolution of page </li>
</ul>
<ul>
<li> New pages with information and images can be explored in Facebook, Twitter, Pinterest and Instagram</li>
<li> User can see on Youtube movies with botanical garden in different seasons</li>
</ul>
<p><em>View information on About us page</em></p>
<ol>
<li>View information regarding botanical garden</li>
</ol>
<p><em>. Read the Floral Zodiac</em></p>
<p>There will be the ability for both users and system to get and post information</p>
<ul>
<li>Pre-condition: The user is logged in</li>
<li>Post-condition: The required information is diplayed</li>
</ul>
<ol>
<li> View information</li>
</ol>
<ul>
<li> User select from a combobox date of birth</li>
<li> The systemshould be able to post information for the date selected</li>
<li> The user can see the information</li>
</ul>
<p><em>. View Contact information </em></p>
<ul>
<li>Pre-conditions: The user is on the contact page.</li>
<li>Post-conditions: The contact information are displayed on the page</li>
</ul>
<p>There will be the ability of the user to look for information</p>
<ol>
<li> Visualize information on page</li>
</ol>
<ul>
<li>View address </li>
<li>View visiting hoursDaily</li>
<li>View location on map or search for direction</li>
</ul>
<p><em>Login Page</em></p>
<p>The login page gives the user the possibility to either <strong><em>sign in</em></strong> - in case the user already has an account - , to <strong><em>recover the password</em></strong> - in case an already registered user forgot its password- and to <strong><em>sign up</em></strong> - in case the user has no account but plans to create one.</p>
<p>On this page, the user has the possibility to:</p>
<ul>
<li>Join using a social login</li>
<li>Complete the form by :</li>
<ul>
<li>Typing the e-mail used for login</li>
<li>Typing the password</li>
</ul>
</ul>
<p>Another possibility that the user has is to login</p>
<ul>
<li>Using a social profile</li>
<li>Using an already existing account by:</li>
<ul>
<li>Typing the e-mail used for login</li>
<li>Typing the password</li>
</ul>
</ul>
<p>Recover the password for an already existing user by:</p>
<ul>
<li>Typing the e-mail adress </li>
</ul>
<p>In this case the password will be sent on the email automaticaly by the user.</p>
<p><em>Search function</em></p>
<p>The user has the possibility to search for a specific word or phrase in all the content of BoW application. Also the results of the Search are generated by the system and are also displayed to the visitor.</p>
<p><em>Filters on the application</em></p>
<p>The list of exhibits can be filtered depending on the:</p>
<ul>
<li>the level on light needed</li>
<li>the color depending on the Flower color and the Foliage color</li>
<li>the plant type</li>
<li>the main characteristics depending on Height and Season Bloom</li>
<li>other special features</li>
</ul>
<p><strong>GENERAL REQUIRMENTS</strong></p>
<p><strong><em>Usability:</em></strong></p>
<p>One of the main objectives related to the usabilillity was to have an attractive and user-friendly user interface. This objective was tried to be accomplished by creating a very easy to understand behavior of the application so that any user, regardless of age or any other factor, to manage to understand and assimilate all the information provided by the application. Also, we tried to create pages that provide information as succint as possible and comprehensible to users.</p>
<p><strong><em>Supported browsers:</em></strong></p>
<ul>
<li>Internet Explorer 7+</li>
<li>Google Chrome 4+</li>
<li>Mozzila Firefox 2+</li>
</ul>
<p><strong><em>Performance contraints:</em></strong></p>
<ul>
<li>The application can not support more that 1000 users at a time</li>
</ul>
<p><strong><em>Performance requirments:</em></strong></p>
<ul>
<li>The application will be available 24/7</li>
<li>Content on the web app should be loaded in less than 5 sec</li>
</ul>
<p><strong><em>Security</em></strong></p>
<p>The permissions will be assigned depending on the roles. In what comes next a list of the roles and permissions will be presented:</p>
<table>
<tbody>
<tr>
<td>
<p>Registered users</p>
</td>
<td>
<p>Non registeres users</p>
</td>
<td>
<p>Administrator</p>
</td>
</tr>
<tr>
<td>
<p>Sign up</p>
</td>
<td>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
</tr>
<tr>
<td>
<p>Sign in</p>
</td>
<td>
<p>x</p>
</td>
<td>
</td>
<td>
<p>x</p>
</td>
</tr>
<tr>
<td>
<p>Recover password</p>
</td>
<td>
<p>x</p>
</td>
<td>
</td>
<td>
<p>x</p>
</td>
</tr>
<tr>
<td>
<p>Set filter categories</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
</tr>
<tr>
<td>
<p>View filter results</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
</tr>
<tr>
<td>
<p>View exhibit information</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
</tr>
<tr>
<td>
<p>Read Zodiac</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
</tr>
<tr>
<td>
<p>Search</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
</tr>
<tr>
<td>
<p>View Search results</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
</tr>
<tr>
<td>
<p>Translate content</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
</tr>
<tr>
<td>
<p>Zoom in/out</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
<td>
<p>x</p>
</td>
</tr>
</tbody>
</table>
<p><strong>PASSWORD RULLS</strong></p>
<p>For security reasons, the passwords must meet the following criteria:</p>
<ul>
<li>Password may be a combination of ASCII characters</li>
<li>Passwords must have between 10 and 22 characters</li>
<li>Passwords will be key sensitive</li>
</ul>
<p><strong>REFERENCES</strong></p>
<p><a href="http://www.hobo-web.co.uk/design-website-for-blind/"><strong>http://www.hobo-web.co.uk/design-website-for-blind/</strong></a></p>
<p><a href="http://mashable.com/2014/04/22/website-disability-friendly/"><strong>http://mashable.com/2014/04/22/website-disability-friendly/</strong></a></p>
<p><a href="https://technet.microsoft.com/en-us/library/cc786468(v=ws.10).aspx"><strong>https://technet.microsoft.com/en-us/library/cc786468(v=ws.10).aspx</strong></a></p>
Contact GitHub 
<!DOCTYPE html>
<html lang="ro-RO">
   <head>
      <meta charset="utf-8">
      <meta name="viewport" content="width=device-width">
      <title>Technical report</title>
      <link rel="stylesheet" href="scholarly.css">
      <link rel="stylesheet" href="node_modules/prismjs/themes/prism-coy.css">
   </head>
   <body prefix="schema: http://schema.org/ xsd: http://www.w3.org/2001/XMLSchema# sa: https://ns.science.ai/">
      <header>
         <p class="title">Botanical Garden Web Application </p>
         <p class="subtitle">Technical report</p>
      </header>
      <article id="what" typeof="schema:ScholarlyArticle" resource="#">
         <h1>Botanical Garden Application</h1>
         <h2>Technical Report</h2>
         <section>
            <ol>
               <li property="schema:author" typeof="sa:ContributorRole">
                  <a property="schema:author" typeof="schema:Person">
                  <span property="schema:givenName">Cojocaru</span>
                  <span property="schema:familyName">Lavinia</span>
                  </a>
               </li>
               <li property="schema:author" typeof="sa:ContributorRole">
                  <a property="schema:author" typeof="schema:Person">
                  <span property="schema:givenName">Alexandra</span>
                  <span property="schema:familyName">Sandu</span>
                  </a>
               </li>
            </ol>
         </section>
         <section typeof="sa:Abstract" id="abstract">
            <h2>Abstract</h2>
            <p>
               The BoW application is described as being a Web tool capable to manage information related to a botanical garden. The users - which can use the application both in anonymous mode or using a login via social networks - will be offered different means of consultation and data management for the exhibits. Some of the information provided could be: the popular/scientific name, the origin and the location on the territory, the main characteristics (such as: the addiction climate or soil), the manner of propagation (such as: seeds, seedling), identifying images available both locally or on other servers, period of cultivation, varieties or other related information.
            </p>
         </section>
         <section typeof="sa:Objectives" id="Objectives">
            <h2>Objectives</h2>
            <p>
            <ol>
               <li>To implement a web-based portal to efficiently present our exhibits;</li>
               <li>To have the possibility to share user’s data on social networks;</li>
               <li>To have an attractive and user-friendly user interface;</li>
               <li>To have an application whose content can be adaptive to all kind of users (users with different deficiencies, different ages users, different nationalities users)</li>
               <li>An expected number of at least 10.000 users by the end of the year</li>
               <li>An expected number of at least 3.000 authorized users by the end of the year</li>
            </ol>
            </p>
            <p>
         </section>
         <section typeof="sa:General metrics" id="General metrics">
            <h2>General metrics</h2>
            <ul>
               <li>
                  The user interface has to be intuitive, user-friendly and pleasing to the eye;
               </li>
               <li>
                  The application has to be cross-browser compatible;
               </li>
               <li>
                  The maximum amount of uses for the starters is 1000, and concurrent users 200;
               </li>
               <li>
                  The application must be scalable.
               </li>
            </ul>
         </section>
         <section typeof="sa:Branding" id="Branding">
         <h2>Branding</h2>
         <p>
            The following image represents our logo:
         </p>
          <p>
            The image best represents the main idea of BoW application.
         </p>
          <p>
            In particular, this application incorporates the ambition to create an image of relaxation and a willingness to learn more about the environment that we are living in. Also the application desire is to direct its visitors into appreciating more the beauty of the nature, to protect it and also help it grow. It is also important to not forget that nature has a great impact on our inner senses.
         </p>
         <section typeof="sa:Assumptions" id="Assumptions">
            <h2>Assumptions</h2>
            <p>      
            <ul>
               <li>The application will be web-based one;</li>
               <li>The application will be free to use;</li>
               <li>Any user will be able to access the application through a web-browser, any web-browser and a mobile one;</li>
               <li>The design of the application will be an intuitive one </li>
              <li>The administrator will be the one who will manage all the user rights and also the content of the application</li>
            </ul>
         </section>
         <section typeof="sa:General arhitecture of the application" id="generic-arhitecture">
     
		 <section typeof="sa:Logic requirements" id="Logic-requirementsts">
            <h2>Logic requirements</h2>
            <h3>1. Login module</h3>
       <p>
            In what comes next we are going to illustrate a series of diagrames which will create
an overview of the use cases:

         </p>
       <p> Nonregistered user </p>
            <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/UC_NONReg.PNG" width="880" height="655">
               <figcaption>
                  Figure 1. Use case of the login module for a nonregistered user
               </figcaption>
            </figure>
       <p> Registered user </p>
            <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/UC_REg.PNG" width="880" height="655">
               <figcaption>
                  Figure 1. Use case of the login module for a registered user
               </figcaption>
            </figure>
       <p> System </p>
            <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/UC_SYStem.PNG" width="880" height="655">
               <figcaption>
                  Figure 1. Use case of the login module from the system point of view
               </figcaption>
            </figure>
            
       <section typeof="sa:Software-architecture" id="Software-architecture">
            <h2>Software architecture</h2>
       <p>Regarding the software design of the application, for web app we adopted the multi-tiered architecture as it is also presented also in the following figure:</p>
         <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/architecture.png" width="880" height="655">
               <figcaption>
                  Figure 1. The logic of the app
               </figcaption>
            </figure>
         <p> As it can be seen, the User Interface is represented by the interface from the Browser or from the Mobile. The ‘Client request’ is passing through the User Interface and through the ‘REST API’ which is giving access to the user to the Web resources. This request is after that passing through the ‘Rest Proxy’ which is used for the improvement of the user response time.  </p>
         <p>In what comes next, the system is requesting a few services that APIs can offer in order for our app to cover all the needs of the clients in order to be able to use the Web app and also to achieve the main objectives that they had when using our app. In our application, the user has the possibility to either create a new user – where we will use the ‘Account Service’ – or simply navigate throught the app as an unregistered user. Of course, the permissions will be different for these 2 types of users. The user accounts and all the informations related to our users will be kept on the DataBase. </p>
         <p> Regarding the ‘Stocks Service’, it’s main objective is to keep the stock for both the flower that we have in Our store and the one that are used as exhibits for our Botanical Garden. As you may expect, when a specific product is sold from our store, the stock is updated and also for specific species of seasonal flowers. Moreover, the payments that will be done for the sold flowers from our store will be managed using the ‘Payment Service’.</p>
         <p> The ‘Search Service’ is used for the possibility to filter the content on our app,. in our case we are talking about the exhibits in our botanical garden. The Service will create indexes , load data, execute different queries depending on the filters applied and will return the results. Also, the users have the possibility to Import/Export data from our app. This functionality is facilitated through the ‘Import/Export Service’ which is also managed using the DB.</p>
          <p> Taking into consideration that the user has also the possibilitu to be located in our Botanic Garden and to be guided to the location that he/she wants to get to inside the Garden, we used the ‘Location Services’ provided by Google.</p>
         <p> The functionalities of our web app are determined by all its components which are presented in the next diagram through its main modules and the relationships between them.</p>
         <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/mainmodulesdiagram.png" width="880" height="655">
               <figcaption>
                  Figure 1. The main modules of the application
               </figcaption>
            </figure>
         <p> In the diagram are presented the main service components: Search, Stock and Account Services and the REST API used to create the connection between them. In our case, Google, Facebook and PayPal for the payment of the Orders. </p>
         <p> In what comes next we are going to present the flows of the information within the system and we will attach some data flows diagrams: </p>
         <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/signinsignupdiagram.png" width="880" height="655">
               <figcaption>
                  Figure 1. The authentication service
               </figcaption>
            </figure>
         
         <p>As in the case of many other web applications, the user are of 2 types in the case of this diagram. One type is related to the users that do not have an account and the users that already have one. </p>
         <p>Firstly, we will start with the users that do not have an already existing account and plan on creating a new one. In order to sign up each and everyone of them will have to fill in the ‘Sign up’ form and Submit it. As a results of this action, the system will send an e-mail confirmation than will need to be accepted by the user in order for the sign up to be complete. </p>
         <p>And here is where the second type of user is taken into consideration. This time the user has an account created. In this case, the user has the possibility to Login using the form. Once the ‘Login’ form is filled in, the system will check the information provided also in the Users Table where all the information related to the Users are managed. In case the login can not be done because maybe the user forgot the password or the user simply wants to change the password as a security measure, the system provides the possibility to change the password via e-mail and confirmation. Once Logged in, of course, the user has also the possibility to Log out.</p>
         <p>In the next part of the technical report, we will present the rights that the register/nonregistered users have among the functionalities of our web application. </p>
         <p>In what will be seen in the below figure, we will describe the main functionalities of our application taking into consideration  the rights of the users. This time we have 2 other types of uers, the logged in and the one that are not logged in which will be refered to as visitors.  </p>
         <p>The logged in users will have the possibilities to place orders which will be managed in the table with the same name and also pay the order using the order details. All the payment details will be stored in the Payments table. This type of users will also have the possibility to search into the list of exhibits using different filter functions. The search results will provide also more information about the flowers which will be returned as a result of applying the filters. All the details for the exhibits will be stored in the table with the same name. For each of the resulted flowers, the user has the possibility to add different comments which are managed in the Comments table. </p>
         <p>As a difference, the visitors only have the possibility to preview the comment added by the logged in users. They will not be able to add any opinion. But they will be able to filter the Store list and also the list of exhibits of the  </p>
         <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/usersflowdiagram.png" width="880" height="655">
               <figcaption>
                  Figure 1. The functionalitites for each type of user
               </figcaption>
            </figure>
         <p>Regarding the data flows and the interactions between the objects, our web application is implemented using the Model-View-Controller (MVC) software design pattern, which is represented through the following sequence diagrams: </p>
         <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/orderandpaymentdiagram.png" width="880" height="655">
               <figcaption>
                  Figure 1. Order Process
               </figcaption>
           </figure>
           <p>For a better understanding of the diagram we will present the use case on which it is based. In this case, the user while navigating through Our Store navigator and selecting the item, the system is calculating the Total value that should be paid and is creating a check out in order for the payment to be performed. The payment in our case is performed using a third-party transaction.</p>
           <p>In what comes next, we are going to present sequence diagram related to the user login.</p>
          <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/logindiagram.png" width="880" height="655">
               <figcaption>
                  Figure 1. Login Process
               </figcaption>
           </figure>
         <p>In this case, the user is using the ‘Log in’ function from the Home Page of our app and the request is sent to the system, after the login details are checked and the search in performed in the DB taking into consideration the indexes and is returning the results that can be both as an error message informing the user that the login data is not the correct one and also as a validation message, letting the user perform the login.</p>
         <p>Once logged in the user has also the possibility to add any comment at the page for each of the products from our store. This functionality will be presented in the next diagram:</p>
         <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/commentdiagram.png" width="880" height="655">
               <figcaption>
                  Figure 1. Comment Functionality
               </figcaption>
           </figure>
         <p>Once the post will be added by the user, the system is the one who validates it and sends the data to the data base in order to be recorded. After validating the comment, it presence will be seen in the Comments list also by the registered users and the visitors of the app.</p>
         <p>Moreover, we will attach also the diagram related to the functionality of filtering the data. </p>
          <figure typeof="sa:Image">
               <img src="https://raw.githubusercontent.com/laviniacojocaru/ProjectSOA2016/master/searchfilterdiagram.png" width="880" height="655">
               <figcaption>
                  Figure 1. Filter Functionality
               </figcaption>
            <p>Once the user has selected the filters that should be applied, the Controller is taking over the search query and is sending it to the data base through the Filter Manager for each of the filters that our application has. The results are send to the controller and displayed in the View. </p>
         
           
         
         
         
            <h2>References</h2>
            <dl>
               <dd id="ref-nyt" typeof="schema:ScholarlyArticle"
                  resource="http://www.hobo-web.co.uk/design-website-for-blind/">
                  <cite property="schema:name"><a
                     href="http://www.hobo-web.co.uk/design-website-for-blind/">THow To Design Websites For Blind/Visually Impaired, Deaf, Disabled & Dyslexic Visitors</a></cite>,
                  by
                  <span property="schema:author" typeof="schema:Person">
                  <span property="schema:name">Shaun Anderson</span>
                  </span>;
                  <time property="schema:datePublished" datetime="2014-03" datatype="xsd:gYearMonth">MAY 17TH, 2016
</time>.
               </dd>
               <dd id="ref-sa-ontology" typeof="schema:ScholarlyArticle"
                  resource="http://mashable.com/2014/04/22/website-disability-friendly/">
                  <cite property="schema:name"><a
                     href="http://mashable.com/2014/04/22/website-disability-friendly/">9 Simple Tips for Making Your Website Disability-Friendly</a></cite>,
                  by
                  <span property="schema:author" typeof="schema:Person">
                  <span property="schema:name">YOHANA DESTA</span>
                  </span>;
                  <time property="schema:datePublished" datetime="2015-09" datatype="xsd:gYearMonth">APR 22, 2014</time>.
               </dd>
    
               <dd id="ref-vernacular" typeof="schema:ScholarlyArticle" resource="https://technet.microsoft.com/en-us/library/cc786468(v=ws.10).aspx">
                  <cite property="schema:name"><a href="https://technet.microsoft.com/en-us/library/cc786468(v=ws.10).aspx">Passwords must meet complexity requirements</a></cite>,
                  by
                  <span property="schema:author" typeof="schema:Person">
      <span property="schema:name">Microsoft</span>
                  </span>;
                  <time property="schema:datePublished" datetime="2015-10" datatype="xsd:gYearMonth">10/23/2009</time>.
               </dd>
            </dl>
         </section>
      </article>
      <footer>
      </footer>
   </body>
</html>