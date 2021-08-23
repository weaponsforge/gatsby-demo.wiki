## Description

Gatsby is a good **static** blog-like site generator that uses React. It offers the basic features of CRA with room for more dev-friendly options geared for static website templates. Nowadays (2021), its also ready to generate **dynamic** websites.

This tutorial discuss how to set-up and use Gatsby 3.14.

## Content

- [Requirements](#requirements)
- [Gatsby CLI Installation](#gatsby-cli-installation)
- [Create a new Gatsby Project](#create-a-new-gatsby-project)
- [Create a Gatsby Website](#create-a-gatsby-website)
- [Add Features with Plugins](#add-features-with-plugins)
- [Query for Data with GraphQL](#query-for-data-with-graphql)
- [Transform Data to Use MDX](#transform-data-to-use-mdx)
- [Create Pages Programmatically from Data](#create-pages-programmatically-from-data)
- [Add Dynamic Images from Data](#add-dynamic-images-from-data)
- [References](#references)

## Requirements

1. NodeJS (v12.13 or newer)
2. Git
3. Gatsby command line interface (CLI)
4. Visual Studio Code (recommended)

## Gatsby CLI Installation

> **Note:** Please make sure you have the other prerequisites installed before proceeding

1. Install the Gatsby CLI.  
`npm install -g gatsby-cli`
2. Verify the gatsby cli installation. Version should be v3 or newer.  
`gatsby --version`
3. See the available [commands](https://www.gatsbyjs.com/docs/gatsby-cli/).  
`gatsby --help`

## Create a new Gatsby Project

1. Run the command:  
`gatsby new`
2. Use arrow up/down keys and press Enter to select, when prompted with questions. 
   - *"What would you like to call your site?"* - **(blog)** (or any project name)
   - *"What would you like to name the folder where your site will be created?"* - **(press Enter, or type another name)**
   - *"Will you be using a CMS?"* - **No (or I’ll add it later)**
   - *"Would you like to install a styling system?"* - **No (or I’ll add it later)**
   - *"Would you like to install a styling system?"* - **No (or I'll add it later)**
   - *"Would you like to install additional features with other plugins?"*
      - **Build and host for free on Gatsby Cloud**
      - (feel free to explore other options)
3. Go to the project folder after the gatsby app is created.  
`cd blog`
4. Start the local development server.  
`npm run develop`
5. View the local app.  
`http://localhost:8000/`

## Create a Gatsby Website

> The steps follow on from the section **[Create a new Gatsby Project](create-a-new-gatsby-project)**.

1. **Page Components** - Create regular React components inside `/src/pages/<component-name>` i.e., **about.js**
   - > **Note:** Gatsby will automatically create a route using the filename on http://localhost:8000/about
   - Page components follow a layout which also correspond to the html <title>, <header>, etc DOM.
      ```
      <div>
         <title>My Blog</title>
         <header>My Bloh</header>
         <nav>
           <ul>
             <li>
                <Link to='/'>Home</Link>
             </li>
             <li className={navLinkItem}>
               <Link to='/about'>About</Link>
             </li>
           </ul>
         </nav>
         <main>
           <h1>My Blog Site</h1>
           <p>Hello, World!</p>
         </main>
      </div>
      ```
2. **Building-Block Components** - Create page layout compnents under `/src/components/<component-name>` i.e., navbar.js
   - You can "import" and use the component to the components inside `/src/pages/*`
3. You can use gatsby's pre-built component **<Link>** for navigation on routes.
   - `<Link to='/about'>About</Link>`
4. Use **CSS modules** to style your components. Gatsby supports CSS modules by default, but other styling libraries can also be configured and used.
   - Create a CSS module file under `/src/components/layout.module.css`. CSS modules also follow the same syntax as regular CSS files.
   > **Note:** Take note of the **.module.css** extension name. This tells gatsby that the file is a CSS module.
   - Import the CSS styles on components. CSS module classes are separated by hyphens, and they are imported in camel-case.  
      ```
      import {
         container,
         heading,
         navLinks,     // .nav-links
         navLinkItem,  // /nav-link-item
      navLinkText      // .nav-link-text
      } from './layout.module.css'
      ```
   - Use the imported CSS class names on parts of the component, using React's **className** prop.  
      - `<div className={navLinks}>`

## Add Features with Plugins

We can also use various gatsby plugins from the [Gatsby Plugin Library](https://www.gatsbyjs.com/plugins). We will use the **gatsby-plugin-image** to enhance and optimize static images rendering.

1. Install the **gatsby-plugin-image** plugin along with its peer dependencies. 
   - Always refer to the target gatsby plugin's web page to view more information on its required dependencies.
   - `npm install gatsby-plugin-image gatsby-plugin-sharp gatsby-source-filesystem`
2. Open **gatsby-config.js** and add **gatsby-plugin-image** and **gatsby-plugin-sharp** on the **plugins** array.  
   ```
   ...
   plugins: [
       "gatsby-plugin-gatsby-cloud",
       "gatsby-plugin-image",
       "gatsby-plugin-sharp",
   ],
   ```
3. Use **<StaticImage>** to load and display images.
   - Import: `import { StaticImage } from 'gatsby-plugin-image'`
   - Use in components:  
      ```
      <StaticImage
          alt='Clifford, a reddish-brown pitbull, posing on a couch and looking stoically at the camera'
          src='../images/cute-puppies.jpg'
      />
      ```
   - The relative file path in **src** can also be replaced with remote image URLs.
4. Create a static image asset directory and store local images here.
   - `/src/images`
   - Image files can be referenced as `'../images/cute-puppies.jpg'`


## Query for Data with GraphQL

Gatsby uses GraphQL to organize queries and data in components. GraphQL in gatsby can query remote data, as well as data that on the file system during runtime.

### Some key points to consider:

- **Page Components** (i.e., /src/blog, /src/about, etc) calls the GraphQL query **outside** the component by exporting a GraphQL query. Gatsby runs this query during build time, and the response data becomes available as a **data** props which the component can consume.
   - Page Components use **page query**
- **Building-Block Components** (layouting components) call GraphQL queries **inside** the component by using gatsby's **useStaticQuery** hook.
   - **useStaticQuery** can only be used once per file. Merge multiple queries into a **query** object inside the GraphQL query.
- **GraphiQL** - You can view and experiment available GraphQL queries on `http://localhost:8000/___graphql`.
   - Click to toggle the dropdown boxes.
   - **Blue** items correspond to data fields that you can query for (they will be returned in the response)
   - **Purple** items accept additional arguments that can be used to filter data returned in the response

### Steps

> **Goal:** List the Blog posts titles on a page. The blog posts names will come from MDX filenames on the file system.

1. Configure the **gatsby-source-filesystem** in **gatsby-config.js**.
   - **gatsby-source-filesystem** was previously installed as a peer dependency for **gatsby-plugin-image**. Install gatsby-source-filesystem if its not yet already installed.
   - Add **gatsby-source-filesystem** in the `plugins` array.  
      ```
      plugins: [
         "gatsby-plugin-gatsby-cloud",
         "gatsby-plugin-image",
         "gatsby-plugin-sharp",
         {
           resolve: "gatsby-source-filesystem",
           options: {
             name: `blog`,
             path: `${__dirname}/blog`
           }
         }
     ],
     ```
2. Use GraphiQL to render the site title on a **Building Block Component** (Layout.js)
   - We will use GraphiQL to fetch data from **gatsby-config.js**.
   - Open the **site** field dropdown on GraphiQL's page.
      - Click **siteMetadata** -> **title**
   - Click the Execute Query (Play) button.
   - View the rightmost window for the expected response
   - Copy the query, excluding the default **My Query** name
   - Use **useStaticQuery** on Layout.js to execute the GraphQL query, copied from the previous step.
      ```
      import { useStaticQuery, graphql } from 'gatsby'
      const Header = () => {
        const data = useStaticQuery(graphql`
          query {
            site {
              siteMetadata {
                title
              }
            }
          }
        `)
         return (
            <header>
               <h1>{data.site.siteMetadata.title}</h1>
            </header>
            )
      }
      ```

3. Use GraphQL to list the names of blog posts files (MDX files) on a **Page Component** i.e., on /src/pages/blog.js.
   - Create (3) MDX files in **/blog**. Any filename ending in .mdx extension will do.
   - Checkout GraphiQL's **allFile** -> **nodes** -> **name** and copy the query.
   - **Note:** Unlike **Building Block Components**, GraphQL queries for **Page Components** should be called **outside** without using the `useStaticQuery` hook. See the following code:  
   - Code
      ```
      import { graphql } from 'gatsby'
      const BlogPage = ({ data }) => {
         return (
           <Layout pageTitle='My Blog Posts'>
             <p>My cool posts will go in here</p>
             <ul>
               {
                 data.allFile.nodes.map(node => (
                   <li key={node.name}>
                     {node.name}
                   </li>
                 ))
               }
             </ul>
           </Layout>
         )
      }
      export const query = graphql`
         query {
           allFile {
             nodes {
               name
             }
           }
         }
      `
      ```


## Transform Data to Use MDX

> **Goal:** Render the MDX file content using **transformer plugins**. This time, we will also fetch the MDX file content using **gatsby-plugin-mdx** because it isn't available when using gatsby-source-filesystem.

### Steps - Install the Required Plugins

1. Add some markdown data on the MDX files in /blog/*.mdx.
   - Append frontmatter data at the top of each file, followed by markdown syntax i.e.  

      ```
      ---
      title: "My First Post"
      date: "2021-07-23"
      ---
      This is my first blog post! Isn't it *great*?
      ```
2. Install the **gatsby-plugin-mdx** to process and render the MDX file content.  
   - `npm install gatsby-plugin-mdx @mdx-js/mdx @mdx-js/react`
   - Add `gatsby-plugin-mdx` in the **gatsby-config.js** plugins array.
   - this will make the `allMdx` amd `mdx` fields available in the GraphQL queries
   - The **<MDXRenderer> component will be available to render the posts' MDX content in JSX 
3. Install [**gatsby-remark-images**](https://www.gatsbyjs.com/plugins/gatsby-remark-images/) to generate responsive images when using the Markdown image syntax `![alt](image url)`
   - This plugin requires **gatsby-plugin-sharp**. Also install this, if its not yet installed.
   - `npm install gatsby-remark-images gatsby-plugin-sharp`
   - Update **gatsby-config.js**
      ```
      ...
      plugins: [
         ...
         "gatsby-plugin-sharp",
         {
            resolve: `gatsby-plugin-mdx`,
            options: {
               gatsbyRemarkPlugins: [
                  {
                     resolve: `gatsby-remark-images`,
                     options: {
                       maxWidth: 650,
                     }
                   },
               ]
            }
         }
      ]
      ```
4. Install [**gatsby-remark-prismjs**](https://www.gatsbyjs.com/plugins/gatsby-remark-prismjs/) to add syntax highligting to code blocks.
   - `npm install gatsby-transformer-remark gatsby-remark-prismjs prismjs`
   - Pick a **prismJS** [theme](https://github.com/PrismJS/prism/tree/1d5047df37aacc900f8270b1c6215028f6988eb1/themes) or create your own. Create a **gatsby-browser.js** file in  the root directory and add the following:
`require("prismjs/themes/prism-solarizedlight.css")`
   - Update **gatsby-config.js**. Refer to attached file for more information.
5. Install [**gatsby-remark-autolink-headers**](https://www.gatsbyjs.com/plugins/gatsby-remark-autolink-headers/) to create links for all headers in the Markdown content.
   - `npm install gatsby-remark-autolink-headers`
   - Include this plugin in the **gatsby-config.js** plugins array. 
   > **Note:** If you are using **gatsby-remark-prismjs**, make sure that its listed **after** gatsby-remark-autolink-headers.

### Steps - Use GraphiQL to create queries from allMdx

1. Read/fetch the blog posts' title from the MDX file content.
   - Launch the GraphiQL site. Check out the items under `allMdx` and `mdx`.
   - Click/open **allMdx** -> **nodes** -> **frontmatter/id** -> **date** -> **title**
   - Sort the respons in descending order. Click **allMdx** -> **sort** 
      - Select **fields** = `frontmatter__date`
      - Select **order** = `DESC`
   - Execute the query. Take note of the response and copy the query.

2. Render the blog posts' title from the MDX file content.
   - Open **blog.js**. Replace the graphql query with the new query from #1.
   - Update the content inside `<ul>` to render more data.
      ```
      {
          data.allMdx.nodes.map((node) => (
            <article key={node.id}>
              <h2>{node.frontmatter.title}</h2>
              <p>Posted: {node.frontmatter.date}</p>
            </article>
          ))
      }
      ```
3. Render the blog posts' content.
   - import **MDXRenderer** `import { MDXRenderer } from 'gatsby-plugin-mdx'` 
   - Append the following code inside the `<article>` tag.
      ```
      <MDXRenderer>
         {node.body}
      </MDXRenderer>
      ```

## Create Pages Programmatically from Data

> **Goal:** Use a common **Page Component** to dynamically render post blog data, based from the route and **mdx** data.

### Notes to Recall

Gatsby automatically creates routes for **Page Components** under /src/pages. Additionally, Gatsby uses an internal **File System Route API** to generate routes.

### Steps

1. Create a /blog directory under /src/pages
   - `/src/pages/blog`
   - Rename **/src/pages/blog.js** and move to **/src/pages/blog/index.js**
2. Create a dynamic Page component inside /src/pages/blog, whose filename will be a blog post's slug.
   - Gatsby's File System Route API automatically injects a **pageContext** props, containing the `id` and `slug` of a markdown file when we create a page using the File System API.
   - Other fields can also be used for filename, but we'll use **slug** since its more intuitive. 
   - Create the dynamic page component - **BlogPost**, named from the data source and field:  
`{mdx.slug}.js`
3. Create a GraphQL query to fetch a single blog post.
   - We will use **mdx** instead of **allMdx**, since we are dealing with single data.
   - Check/select the `id`, `slug`, `frontmatter` (date, title) and `body`
   - We'll need to match the query with a **dynamic variable**, to be able to fetch specific data. We will use the **id** for dynamic variable, which also becomes available dynamically from **pageContext** every time a new page (created using the File System API) is rendered. Play around with the following query on GraphiQL, then call it outside on the **BlogPost** component.
      ```
      query ($id:String) {
         mdx(id: {eq: $id}) {
            id
            slug
            frontmatter {
              date(formatString: "MMMM D, YYYY")
              title
            }
            body
         }
      }
      ```
4. Import the **MDXRender** and render the `{data.mdx.body}` on **BlogPost**
5. Add links to each **BlogPost** on the blog index page.
   - Create a `<Link>` on each blog post title.
      ```
      {
         data.allMdx.nodes.map(node => (
            <Link to={`/blog/${node.slug}`}>
              {node.frontmatter.title}
            </Link>
         ))
      }
      ```

## Add Dynamic Images from Data

> **Goal:** Render a hero image on each Markdown blog post. Use **GatsbyImage** to render images instead of **StaticImage**. GatsbyImage is most preferred to be used when the image source is dynamic or changing. StaticImage is best for rendering static images from static/unchanging data sources.

### Steps

1. Organize the markdown files directory.
   - Create directories inside **/blog** (in the root directory) that corresponds to the name of each markdown file.
   - Move each markdown file to its similar-named directory.
   - Rename each mdx file to `index.js`
2. Download a hero image for each markdown post. Store the image in its corresponding markdown post directory.
3. Update each markdown file. Add the following on the `frontmatter`.
4. Install **gatsby-transformer-sharp**.  
   - `npm install gatsby-transformer-sharp`
   - Add it to the last of the plugins array in **gatsby-config.js**
5. Update the GraphiQL Query (see attached file).
6. Use **GatsbyImage**  
`<GatsbyImage image={image} alt={data.mdx.frontmatter.hero_image_alt}/>`

---

## References

[[1]](https://www.howtographql.com/) - how to graphql  
[[2]](https://www.gatsbyjs.com/docs/tutorial) - gatsby tutorial  
[[3]](https://www.gatsbyjs.com/docs/how-to/) - how to guides  
[[4]](https://www.gatsbyjs.com/docs/reference/) - reference guides  
[[5]](https://www.gatsbyjs.com/plugins) - gatsby plugins  
[[6]](https://trello.com/c/DRRQBZ6v) - notes