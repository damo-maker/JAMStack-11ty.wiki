```njk
<nav class="site-nav family-sans navbar navbar-expand-md bg-dark navbar-dark sticky-top py-0">
  <div class="container-fluid">
    <button type="button" class="navbar-toggler my-2 my-md-0" 
      data-toggle="collapse" data-target="#myTogglerNav"
      aria-controls="myTogglerNav" aria-label="Toggle Navigation">
      <span class="navbar-toggler-icon"></span>
    </button>

    <div class="navbar-brand text-uppercase">
      <a class="text-light" href="/"><i class="fas fa-cube mr-2"></i>JAMStack</a>
    </div>

    <div class="collapse navbar-collapse text-center mt-0" id="myTogglerNav">
      <div class="navbar-nav ml-auto font-weight-regular text-uppercase">
        
        <a class="nav-item nav-link" href="/"><i class="fas fa-home"></i></a>


          <a class="nav-item nav-link" href=""></a>

        <a class="nav-item nav-link" href="/posts/0">posts</a>
        <div class="nav-item dropdown">
          <a class="nav-link dropdown-toggle" href="#" id="userDropdown" role="button" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
            <i class="fas fa-user"></i>
          </a>
          <div class="dropdown-menu dropdown-menu-right" aria-labelledby="userDropdown">
            <a class="dropdown-item text-capitalize" href="">About Me</a>
            <div class="dropdown-divider"></div>

            <a class="dropdown-item text-capitalize" target="_blank" href="">
              <i class=" text-secondary mr-2"></i>
            </a>

          </div>
        </div>
      </div>
    </div>
  </div>
</nav>
```