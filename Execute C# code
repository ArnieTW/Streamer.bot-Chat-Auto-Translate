using System;
using System.Collections.Generic;
using System.Linq;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;
public enum sourceType { stUndefined, stTwitch, stKick };

public class CPHInline
{
    // Allows ignoring users PER source, in structure of <sourceType, username>
    // prevents issues if you have different people with same usernames on different platforms, same people on different platforms will need to be added for each platform...
	private (sourceType, string)[] ignoredUsers = new[]{ (sourceType.stTwitch, "fulltimeslob"), (sourceType.stTwitch, "c0unter_attack"), ( sourceType.stTwitch, "1ue999" ),
                                                        ( sourceType.stTwitch, "z3rodamage" ), ( sourceType.stTwitch, "deusxnexus" ), ( sourceType.stTwitch, "forkus01" ) };

    // TTS setting after translations, for different returned language, you can setup a different TTS ALIAS, in structure of <language_code, tts_alias>
    private (string, string)[] translateSettings = new[] { ( "ja", "JapanesePreTrans" ) };
	private string[] ignoredBots = { "streamelements", "nightbot", "moobot", "wizebot", "streamlabs" };
	private static HttpClient httpClient;
	private string apiKey = null;
    private string[] understoodLanguages = Array.Empty<string>();
    private string transToLang, defaultTTS;
	private TwitchUserInfo twBroadcaster, twBot;
	private KickUserInfo kickBroadcaster, kickBot;
	private sourceType Source
    {
        get
        {
            CPH.TryGetArg("commandSource", out string commandSource);
            commandSource = commandSource?.ToLowerInvariant() ?? "";
            switch (commandSource)
            {
                case "kick":
                    return sourceType.stKick;
                case "twitch":
                    return sourceType.stTwitch;
                default:
                    return sourceType.stUndefined;
            }
        }
    }
	private class TranslationResponse
	{
		public Data data { get; set; }

		public class Data
		{
			public Translation[] translations { get; set; }
		}

		public class Translation
		{
			public string translatedText { get; set; }
			public string detectedSourceLanguage { get; set; }
		}
	}
    public void Init()
    {
        httpClient = new HttpClient();
        twBroadcaster = CPH.TwitchGetBroadcaster();
        twBot = CPH.TwitchGetBot();
        kickBroadcaster = CPH.KickGetBroadcaster();
        kickBot = CPH.KickGetBot();

        apiKey = CPH.GetGlobalVar<string>("translator_apikey", true);
        if (string.IsNullOrWhiteSpace(apiKey))
        {
            CPH.LogError("[Translation API] API Key is not set. Please set the 'translator_apikey' global variable.");
            return;
        }
        transToLang = CPH.GetGlobalVar<string>("translator_target_lang", true) ?? "en";
        defaultTTS = CPH.GetGlobalVar<string>("translator_default_tts", true) ?? "";
        understoodLanguages = GetUnderstoodLanguages();
    }

	public void Dispose()
    {
        httpClient?.Dispose();
        CPH.LogDebug("[Translation API] HttpClient disposed");
    }

	public bool Execute()
	{
		try {
			CPH.TryGetArg( "messageStripped", out string inputText );
			CPH.TryGetArg( "userName", out string userName );     // Username (login name)
			CPH.TryGetArg( "user", out string user ); // Display name
			CPH.LogDebug( $"[Translation API] Translation requested for: \"{inputText}\" by {user}" );

			if ( ShouldIgnoreUser( userName ) || shouldIgnoreText( inputText ) ){
				CPH.LogDebug( $"[Translation API] " + user + " Ignored Translation: " + inputText );
				return false;
			}

			TranslateAndRespond( inputText, userName, user ).Wait();
			return true;
		} catch ( Exception ex ){
			CPH.LogError( ex.Message );
			return false;
		}
	}
    private string[] GetUnderstoodLanguages()
    {
        string[] temp = Array.Empty<string>(); // Initialize with empty array
        string understoodLanguagesStr = CPH.GetGlobalVar<string>("translator_understood_langs", true);

		if (!string.IsNullOrWhiteSpace(understoodLanguagesStr))
		{
			temp = understoodLanguagesStr.Split(new[] { ',' }, StringSplitOptions.RemoveEmptyEntries)
				.Select(lang => lang.Trim().ToLowerInvariant())
				.ToArray();
		}

        // Ensure transToLang is included in understoodLanguages if it's not already there
        if (!Array.Exists(temp, lang => string.Equals(lang, transToLang, StringComparison.OrdinalIgnoreCase)))
        {
            var tempList = new List<string>(temp) { transToLang.ToLowerInvariant() };
            temp = tempList.ToArray();
        }
        return temp;
    }   
	// Get TTS alias for a detected language
    private string GetTTSAlias(string detectedLanguage)
    {
        if (string.IsNullOrWhiteSpace(detectedLanguage))
            return defaultTTS;

        // Search for the language in translateSettings
        var setting = Array.Find(translateSettings, item =>
            string.Equals(item.Item1, detectedLanguage, StringComparison.OrdinalIgnoreCase));

        // Return the TTS alias if found, otherwise return the default TTS
        // Check if setting is not default (null, null) and has a valid alias
        return (!string.IsNullOrWhiteSpace(setting.Item1) && !string.IsNullOrWhiteSpace(setting.Item2)) 
            ? setting.Item2 
            : defaultTTS;
    }

	private async Task TranslateAndRespond( string inputText, string user, string displayUser )
	{
		try
		{
			string url = $"https://translation.googleapis.com/language/translate/v2?key={apiKey}";
			var payload = new
			{
				q = inputText,
				target = transToLang,
				format = "text"
			};

			string jsonPayload = JsonConvert.SerializeObject( payload );
			var content = new StringContent( jsonPayload, Encoding.UTF8, "application/json" );

			var response = await httpClient.PostAsync( url, content );
			if ( response.IsSuccessStatusCode )
			{
				string responseString = await response.Content.ReadAsStringAsync();
				var result = JsonConvert.DeserializeObject<TranslationResponse>( responseString );

				if (result?.data?.translations == null || result.data.translations.Length == 0)
				{
					CPH.LogError("[Translation API] Invalid translation response - no translations found");
					return;
				}

				var translation = result.data.translations[ 0 ].translatedText;
				var detectedLang = result.data.translations[ 0 ].detectedSourceLanguage;

				CPH.LogDebug( $"[Translation API] Detected Language: {detectedLang}" );

				if ( Array.Exists( understoodLanguages, lang => lang.Equals( detectedLang, StringComparison.OrdinalIgnoreCase ) ) )
					return;

				SendMessage( $"@{user} ( {detectedLang} => {transToLang.ToUpper()} ) said: {translation}" );

				// Get the appropriate TTS alias for the detected language
				string ttsAlias = GetTTSAlias(detectedLang);
				
				if (!string.IsNullOrWhiteSpace(ttsAlias))
				{
					// Use original text for pre-translation TTS if available, otherwise use translated text
					if (translateSettings.Any(setting => string.Equals(setting.Item1, detectedLang, StringComparison.OrdinalIgnoreCase)))
					{
						// Language has specific TTS setting, use original text
						CPH.TtsSpeak(ttsAlias, $"{displayUser} {inputText}");
					}
					else
					{
						// Use default TTS with translated text
						CPH.TtsSpeak(ttsAlias, $"{displayUser} translated: {translation}");
					}
				}
			}
			else
			{
				CPH.LogError( $"[Translation API] Google Translate API failed with status: {response.StatusCode}" );
			}
		}
		catch ( Exception ex )
		{
			CPH.LogError( "[Translation API] Error: " + ex.Message );
		}
	}
	private void SendMessage(string Message)
	{
		sourceType CurrSource = Source;
		switch (CurrSource)
		{
			case sourceType.stTwitch:
				CPH.SendMessage(Message);
				break;
			case sourceType.stKick:
				CPH.SendKickMessage(Message);
				break;
			default:
				CPH.LogError("[Translation API] Unsupported source type for sending messages.");
				break;
		}		
	}
	// Search function to find if a username exists in ignoredUsers for a particular source type
    private bool SearchIgnoredUsers(string username, sourceType source)
    {
        if (string.IsNullOrWhiteSpace(username))
            return false;

        username = username.ToLowerInvariant();

        return Array.Exists(ignoredUsers, item =>
            item.Item1 == source &&
            string.Equals(item.Item2, username, StringComparison.OrdinalIgnoreCase));
    }
    
	private bool ShouldIgnoreUser( string username )
	{
		username = username.ToLowerInvariant();

        sourceType CurrSource = Source;

        if( CurrSource == sourceType.stTwitch )
        {
            string twBotUsername = twBot?.UserName?.ToLowerInvariant() ?? "";
            string twBroadcasterUsername = twBroadcaster?.UserName?.ToLowerInvariant() ?? "";
            if ( ( username == twBotUsername ) || ( username == twBroadcasterUsername ) )
                return true;
        }
        if( CurrSource == sourceType.stKick )
		{
			string kickUsername = kickBroadcaster?.UserName?.ToLowerInvariant() ?? "";
            string kickBotUsername = kickBot?.UserName?.ToLowerInvariant() ?? "";
			if ( ( username == kickUsername ) || ( username == kickBotUsername ) )
                return true;
		}
        if( SearchIgnoredUsers( username, CurrSource ) )
			return true;

		if (Array.Exists(ignoredBots, b => b == username))
            return true;

		return false;
	}
	
	private bool shouldIgnoreText( string inputText )
	{
		if( string.IsNullOrWhiteSpace( inputText ) )
			return true;
			
		if( inputText.StartsWith( "!" ) )
			return true;
			
		if( double.TryParse( inputText, out _ ) )
			return true;
			
		return false;
	}

}
