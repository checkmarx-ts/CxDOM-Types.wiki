### What does it mean
Comment in code, you can use atomic query FindByRegexExt to extract these CxList element.

Some files (eg. build.gradle) is processed as Groovy language files. However, in a Java Project, have atomic query FindByRegexExt to extract some info.

### Sample Code
```Java
public class Comment {

	// method comment
	public method doSomething() {
		
		
	}
	
}
```


file build.gradle
```Java
apply plugin : 'com.android.application'
  
android
{
    compileSdkVersion 26 defaultConfig
    {
        applicationId "example.mehakmeet.geeksforgeeks"
        minSdkVersion 19
        targetSdkVersion 26
        versionCode 1
        versionName "1.0"
    }
    buildTypes
    {
        release
        {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}
  
dependencies
{
    implementation fileTree(include
                            : [ '*.jar' ], dir
                            : 'libs')
        implementation 'com.android.support:appcompat-v7:26.1.0'
}
```


```C#
int sdkVersion = 0;
bool isInt = false;
string pattern = @"targetSdkVersion\s+([0-9]+)";
CxList targets = All.FindByRegexExt(pattern, "build.gradle", false);
if(targets.Count > 0){
	// Find sdk version in gradle build files
    foreach(CxList comment in targets)	{
        Comment target = comment.TryGetCSharpGraph<Comment>();
        foreach(Match m in new System.Text.RegularExpressions.Regex(pattern).Matches(target.CommentText)){
            isInt = int.TryParse(m.Groups[1].Value, out sdkVersion);
            break;
        }
        break;
    }
}
cxLog.WriteDebugMessage("sdkVersion: " + sdkVersion);
```