# Swagabond Wiki

## Swagabond NuGet Release Process 

1. Issues, enhancement requests, defects, etc are created on the [Github Issues Page](https://github.com/jordanbleu/swagabond/issues)
2. [Milestones](https://github.com/jordanbleu/swagabond/milestones) are created for each planned release 
3. Issues that are planned for a release should be linked to the milestone for that release 
4. As soon as all issues are resolved, we are ready to publish a new NuGet version

## Publishing a new NuGet version 

> [!NOTE]  
> Limited people have access to create tags (and thus, publish new package versions)

1. Locally, pull down the codebase and get latest on `main`
2. `git tag vX.X.X`, where X.X.X is the version number indicated on the milestone 
3. `git checkout vX.X.X` to check out the tag
4. `git push origin vX.X.X` to push the tag
5. Github actions will automatically trigger a NuGet publish [here](https://github.com/jordanbleu/swagabond/actions/workflows/publish.yaml) (not everyone will have access)
6. After the publish finishes, open the milestone from [here](https://github.com/jordanbleu/swagabond/milestones)
7. Create a new release from milestone (button at the top)
8. Import release notes and tweak. Note - these will be linked to from the Nuget page so make the notes nice
9. Save the release

