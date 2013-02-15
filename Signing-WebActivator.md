## Why strong name WebActivator?

I personally would prefer a world where strong naming is not used at all, as strong naming (and the GAC) has been shown through the years to not be the great thing it was meant to be.

The request to strong name WebActivator first came [two years ago](https://bitbucket.org/davidebbo/webactivator/issue/4/assemblies-are-not-signed), and while lots of [discussions](http://nuget.codeplex.com/discussions/247827) happened, I never did it, and took the approach that if someone was using strong naming, they deserved the pain.

But since the requests have kept coming and I can see that it is causing a lot of pain for people, I'm trying to find a way to make 'strong names' happy without hurting the experience for 'simple namers'.

## The proposal

* We create a new WebActivatorEx package (name can be debated)
* That package contains a strong named WebActivatorEx.dll, with WebActivatorEx namespace
* We freeze the assembly version at 2.0
* The private key will *not* be included in the public repo

## Q&A

### What are the steps to upgrade to the new WebActivatorEx package

If you have a package that uses WebActivator today, you are encouraged to upgrade to WebActivatorEx.

The steps to do this are pretty straightforward:

- Uninstall the WebActivator package
- Install the WebActivatorEx package. Note that the display name is still just WebActivator
- Fix namespace references from WebActivator to WebActivatorEx
- Rerelease your package with a newer version

### Are there any drawbacks to this proposal

The only drawbacks that I can see are the transitional pains of changing package name.

Beyond that, I don't know of any drawbacks. Everything should work the same as it does today, but strong named packages will be able to use it.

If you do find drawbacks I may have missed, please do let me know.

### Why not just create a new major version without changing the package/assembly name?

Unfortunately, it just doesn't work. Consider the following scenario:

- Package A uses **simple named** WebActivator 1.x (as is the case for lots of packages today)
- Package B uses **strong named** WebActivator 2.0 (as most new packages would if we did this)
- You write an app that uses A and B, and things blow up, because NuGet will unify to the newer 2.0 (strong named) version, and A.dll won't be able to bind to it.

It won't be a super common situation at first, but give it a few months for new packages to start using WebActivator 2.0, and things will blow up all over the place.

The root of the problem is that you can't have binding redirects that redirect from simple name to strongly named assembly. Binding redirect is only to move up version for a given strong name.


### How will users discover the new package?

One big issue is that when this new package arrives, no one will find it, and everyone will keep using the existing WebActivator, which is what pops up in all the searches.

One possibility here is to convince the NuGet team to transfer the download counts to the new one so it basically takes the place of the old one in the ranking. And we could unlist the old one so it doesn't show up and cause confusion (but it would still be usable by existing projects).

### Why not include the private key in the sources so others can build it?

That was my original plan, but it seems that would have prevented certain folks from taking a dependency on it because of company policy. This would then go against the goal of signing it in the first place, so I chose to keep the private key secret.

By default, if you build it from sources, it will not be signed.

### Doesn't freezing the version at 2.0 create hell when you GAC it?

We don't care, because you're not suppose to GAC it. As in previous question, the reason to strong name it is simply to make it usable from other strong named assemblies. But it is meant to be used in 'bin', and obtained via NuGet.

And here as well, it is not a regression since WebActivator 1.x is not GACable at all.

### I hate the name WebActivatorEx, can't we find a better name?

Sure, I'm open to alternatives. Send them to [@davidebbo](https://twitter.com/davidebbo).

Other names that have come up are SignedWebActivator or WebActivator.Signed. Note that technically, we're dealing with strong naming and not signing here, so that name is inaccurate. I guess it could be StrongWebActivator or WebActivator.Strong.

But one reason I don't like having signed/strong in the name is that while it seems to make sense now to differentiate, in a future where only this new one will be used, it will make for a pretty bad name IMO.