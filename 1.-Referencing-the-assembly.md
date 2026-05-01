# Adding assembly reference to the project

Starting from v4.0.0, each release includes reference files which can be used as assembly references. `AngryLevelLoader-stripped.dll` is the main assembly where method bodies are empty (you can include this file in the git repository). This file preserves the access modifiers of the original assembly. In some cases, you may need to access internal members of Angry (for example, if you need to patch internal methods without reflection). In such cases, `AngryLevelLoader-stripped-publicized.dll` provides a stripped assembly where every non-compiler generated member is made public. If you reference this assembly, you need to mark your C# project as 'Unsafe'. Otherwise, exception will be thrown at runtime upon accessing non-public members.

While the publicized assembly can be used, it is good practice to not use it unless necessary. While public members will be kept intact between updates, there is no guarantee that private members will be unchanged.

# Dealing with asynchronous methods

Because levels are very asset heavy, Angry declares many methods which are run asynchronously using `Task` and `Task<T>`. There are two possible ways to deal with this feature:

## Tasks

```cs
async Task<char> GetLevelRank(BundleContainer bundle, string levelId)
{
	if (!bundle.Loaded)
	{
		// Bundle is not loaded into memory, must be reloaded
		await bundle.ReloadBundle(false, false);
	}

	if (bundle.TryGetLevelContainer(levelId, out LevelContainer level))
		return level.FinalRank;
	return '-';
}
```

### Task continuation

Task objects have a method called `ContinueWith`, which can be used to add a callback that is executed upon successful task completion. However, by default the callback is not necessarily run on the main Unity thread. To overcome this issue, you need to specify the thread in which callback should be called:

```cs
Task reloadTask = bundle.ReloadBundle(false, false);
reloadTask.ContinueWith((task) => {
	Plugin.logger.LogInfo("Task has finished");
}, TaskScheduler.FromCurrentSynchronizationContext());
```

The second argument ensures that callback is called in the same thread as the current one.

## Coroutines

```cs
char rank;

IEnumerator GetLevelRank(BundleContainer bundle, string levelId)
{
	if (!bundle.Loaded)
	{
		// Bundle is not loaded into memory, must be reloaded
		Task reloadTask = bundle.ReloadBundle(false, false);
		yield return new WaitUntil(() => reloadTask.IsCompleted);
	}

	if (bundle.TryGetLevelContainer(levelId, out LevelContainer level))
		rank = level.FinalRank;
	rank = '-';
}

void GetLevelRankAsync(BundleContainer bundle, string levelId)
{
	StartCoroutine(GetLevelRank(bundle, levelId))
}
```