The Friends plugin adds a page to your site that can be accessed under the URL `/friends/`

## Public View
Any visitor (and search engine) can visit this page. To see this page you can use the Incognito Mode of your browser, or you can access it via the menu "Friends → My Public Friends Profile".

<img width="407" alt="friends-public-page-link" src="https://user-images.githubusercontent.com/203408/213645934-a1e7d356-9c6f-4424-890a-4f0c23630ba7.png">

You can edit this page, since it is a regular WordPress page. The easiest way is to click the "Edit Page" link in the Masterbar on the top of the page:

<img width="217" alt="edit-page-menu" src="https://user-images.githubusercontent.com/203408/213646663-e7900939-500e-44a5-b876-7cd854ac0cd1.png">

## Private View
When logged-in, the `/friends/` URL will show your personal Feeds, something like this:
![akirkdemo-frontend-matt](https://user-images.githubusercontent.com/203408/213646974-726b8984-0c9c-4932-be8b-725d70741cdc.png)

You'll notice that this has a different design, independent of your theme. This decision was made because of the huge variety of themes that would otherwise interfere with that structure.

It is possible to modify this UI using additional plugins, you can find out how it can be done in the [developer documentation](Developer-Documentation) for [overriding the templates](Overriding-the-template-files).