<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Home | Jordan Vargas Portfolio</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@6.0.0-alpha.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-B/GM4XqrwHnWXNOWMbloTmrYXZg10cakYGmpfsR/bbzQ6JAJI4ihuyADKLnBgrCe" crossorigin="anonymous">
    <!-- Custom CSS -->
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <header>
        <nav class="navbar md:navbar-expand bg-1 fg-2">
            <div class="container-fluid">
                <a class="navbar-brand" href="index.html">
                    Homepage
                </a>
    
                <button
                    class="btn-icon navbar-toggler"
                    type="button"
                    data-bs-toggle="drawer"
                    data-bs-target="#portfolioNavigation"
                    aria-controls="portfolioNavigation"
                    aria-expanded="false"
                    aria-label="Toggle navigation">
    
                    <span class="navbar-toggler-icon"></span>
                </button>
                <dialog class="drawer drawer-end" tabindex="-1" id="portfolioNavigation" aria-labelledby="navbarTextLabel">
                  <div class="drawer-header">
                    <h5 class="drawer-title" id="navbarTextLabel">Menu</h5>
                  <button type="button" class="btn-close" data-bs-dismiss="drawer" aria-label="Close"></button> 
                  </div>              
                
                   <div class="drawer-body">
                    <ul class="navbar-nav me-auto mb-2 md:mb-0">
                        <li class="nav-item">
                            <a
                                class="nav-link active"
                                aria-current="page"
                                href="index.html">
                                Home
                            </a>
                        </li>
    
                        <li class="nav-item">
                            <a
                                class="nav-link"
                                href="projects.html">
                                Projects
                            </a>
                        </li>
    
                        <li class="nav-item">
                            <a
                                class="nav-link"
                                href="about.html">
                                About
                            </a>
                        </li>
                    </ul>
                </div>
              </dialog>
           </div>
        </nav>
    </header>

    <main>
        <div class="container py-5">
            <h1>Hello, Welcome To My Portfolio</h1>
    
            <p>
                Portfolio homepage coming soon.
            </p>
        </div>
    </main>

    <footer class="site-footer">
        <div class="container">
            <p class="mb-0">
                &copy; 2026 Jordan Vargas Portfolio
            </p>
        </div>
    </footer>

    <script type="module" src="https://cdn.jsdelivr.net/npm/bootstrap@6.0.0-alpha.1/dist/js/bootstrap.bundle.min.js" integrity="sha384-1a/pXj49ZQ1aHEmrJ+gMw1otqoVsYwlEnlD8mIfY2TV03r20Y0CN7uqx1tQogjPL" crossorigin="anonymous"></script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Projects | Jordan Vargas Portfolio</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@6.0.0-alpha.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-B/GM4XqrwHnWXNOWMbloTmrYXZg10cakYGmpfsR/bbzQ6JAJI4ihuyADKLnBgrCe" crossorigin="anonymous">
    <!-- Custom CSS -->
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <header>
        <nav class="navbar md:navbar-expand bg-1 fg-2">
            <div class="container-fluid">
                <a class="navbar-brand" href="index.html">
                    Projects
                </a>
    
                <button
                    class="btn-icon navbar-toggler"
                    type="button"
                    data-bs-toggle="drawer"
                    data-bs-target="#portfolioNavigation"
                    aria-controls="portfolioNavigation"
                    aria-expanded="false"
                    aria-label="Toggle navigation">
    
                    <span class="navbar-toggler-icon"></span>
                </button>
                <dialog class="drawer drawer-end" tabindex="-1" id="portfolioNavigation" aria-labelledby="navbarTextLabel">
                  <div class="drawer-header">
                    <h5 class="drawer-title" id="navbarTextLabel">Menu</h5>
                  <button type="button" class="btn-close" data-bs-dismiss="drawer" aria-label="Close"></button> 
                  </div>              
                
                   <div class="drawer-body">
                    <ul class="navbar-nav me-auto mb-2 md:mb-0">
                        <li class="nav-item">
                            <a
                                class="nav-link active"
                                aria-current="page"
                                href="index.html">
                                Home
                            </a>
                        </li>
    
                        <li class="nav-item">
                            <a
                                class="nav-link"
                                href="projects.html">
                                Projects
                            </a>
                        </li>
    
                        <li class="nav-item">
                            <a
                                class="nav-link"
                                href="about.html">
                                About
                            </a>
                        </li>
                    </ul>
                </div>
              </dialog>
           </div>
        </nav>
    </header>

    <main>
        <section class="container py-5">
            <div class="row">
                <div class="col-12">
                    <h1>Selected Projects</h1>

                    <p>
                        Explore a selection of projects that demonstrate my
                        web design and development skills.
                    </p>
                </div>
            </div>
            <div class="row g-4">
                <!-- Project columns 1 -->
                <div class="col-12 col-md-4">
                    <article class="card h-100">
                        <img
                            src="images/fresno-exchange-design.png"
                            class="card-img-top"
                            alt="Homepage of the Luna and Leaf bookstore website"
                        >
                
                        <div class="card-body">
                            <h2 class="card-title h4">
                                Luna &amp; Leaf Bookstore
                            </h2>
                
                            <p class="card-text">
                                Luna &amp; Leaf is a responsive bookstore website
                                created with semantic HTML and CSS. The project uses
                                a shared color and typography system to create a
                                consistent visual identity.
                            </p>
                
                            <p>
                                <strong>Skills:</strong>
                                Semantic HTML, CSS
                            </p>
                
                            <a href="project-url" class="btn project-btn">
                                View Project
                            </a>
                        </div>
                    </article>
                </div>

                <!-- Project columns 1 -->
                <div class="col-12 col-md-4">
                    <article class="card h-100">
                        <img
                            src="images/infographic-project.png"
                            class="card-img-top"
                            alt="Homepage of the Luna and Leaf bookstore website"
                        >
                
                        <div class="card-body">
                            <h2 class="card-title h4">
                                Luna &amp; Leaf Bookstore
                            </h2>
                
                            <p class="card-text">
                                Luna &amp; Leaf is a responsive bookstore website
                                created with semantic HTML and CSS. The project uses
                                a shared color and typography system to create a
                                consistent visual identity.
                            </p>
                
                            <p>
                                <strong>Skills:</strong>
                                Semantic HTML, CSS
                            </p>
                
                            <a href="project-url" class="btn project-btn">
                                View Project
                            </a>
                        </div>
                    </article>
                </div>

                <!-- Project columns 1 -->
                <div class="col-12 col-md-4">
                    <article class="card h-100">
                        <img
                            src="images/ice-cream-illustrator.png"
                            class="card-img-top"
                            alt="Homepage of the Luna and Leaf bookstore website"
                        >
                
                        <div class="card-body">
                            <h2 class="card-title h4">
                                Luna &amp; Leaf Bookstore
                            </h2>
                
                            <p class="card-text">
                                Luna &amp; Leaf is a responsive bookstore website
                                created with semantic HTML and CSS. The project uses
                                a shared color and typography system to create a
                                consistent visual identity.
                            </p>
                
                            <p>
                                <strong>Skills:</strong>
                                Semantic HTML, CSS
                            </p>
                
                            <a href="project-url" class="btn project-btn">
                                View Project
                            </a>
                        </div>
                    </article>
                </div>
            </div>
        </section>
    </main>

    <footer class="site-footer">
        <div class="container">
            <p class="mb-0">
                &copy; 2026 Jordan Vargas Portfolio
            </p>
        </div>
    </footer>
    <script type="module" src="https://cdn.jsdelivr.net/npm/bootstrap@6.0.0-alpha.1/dist/js/bootstrap.bundle.min.js" integrity="sha384-1a/pXj49ZQ1aHEmrJ+gMw1otqoVsYwlEnlD8mIfY2TV03r20Y0CN7uqx1tQogjPL" crossorigin="anonymous"></script>
</body>
</html>
