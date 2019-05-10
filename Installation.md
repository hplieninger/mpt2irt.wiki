What follows is a list of links and hints that might be useful if installing mpt2irt fails or for creating R packages wrapping rstan more general.

# Installing mpt2irt

In addition to the recommendations in the [README](https://github.com/hplieninger/mpt2irt), I share the `Makevars.win` file that lives in `C:/Users/plieninger/Documents/.R/` on my Windows computer. This differs a little bit from the ones recommended by the RStan team in [Configuration of the C++ Toolchain](https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started#configuration-of-the-c-toolchain) and [create or edit a personal Makevars file](https://github.com/stan-dev/rstan/wiki/Installing-RStan-from-source-on-Windows#configuration), and, to be honest, I have no clue when and why to set it up in either way. The following worked for me:

    CXX14FLAGS=-O3 -Wno-unused-variable -Wno-unused-function
    CXX14 = $(BINPREF)g++ -m$(WIN) -std=c++1y
    CXX11FLAGS=-O3 -Wno-unused-variable -Wno-unused-function

# Creating R Packages Wrapping rstan

* [Step by step guide for creating a package that depends on RStan](https://mc-stan.org/rstantools/articles/minimal-rstan-package.html#stan-files)
* [Discussion on how to set up `.travis.yml`](https://discourse.mc-stan.org/t/rstan-rstantools-travis/6102)
* [Discussion on how to build R packages on Windows (e.g., Makevars, RStudio)](https://discourse.mc-stan.org/t/rstantools-rstan-package-skeleton-failing-with-error-in-getdllregisteredroutines-dllinfo/6848/28)
* It is currently not possible to have both Stan code and *independent* C++ code in one package (see discussions on [discourse.mc-stan.org](https://discourse.mc-stan.org/t/compiled-code-from-stan-and-rcpp/4429/7) and [stackoverflow](https://stackoverflow.com/q/50686623/2563804)).