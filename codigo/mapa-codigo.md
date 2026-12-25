---
tipo: mapa-codigo
generado: sí (herramientas/mapa_codigo.py; no editar a mano; ver herramientas/LEEME.md)
---
# Mapa del código

Formato. proyectos: `Proyecto | framework | ref:proyectos | paq:paquetes`. tipos: `Nombre TipoLíneas | miembros públicos` (C clase, R record, I interfaz, E enum, S struct; `~` interno; `+N` = N más sin listar). contratos: `Operación(parámetros) -> retorno [oneway] !fallas`. tablas: `Tabla | script | columnas`. Qué hace cada proyecto: [[sistemas]]. Valores: [[valores]]. Qué caso de uso usa cada cosa: `python3 herramientas/ver.py casos`.

# huella
repo=bastion commit=42f324ec rama=main generado=2026-12-24
huella: archivos=1489 lineas=143760 codigo=39555957 sql=5a823b41
# solucion
Bastion.slnx
# proyectos
Bastion.Client.Networking | heredado | ref:Bastion.Contracts | paq:System.ServiceModel.NetTcp,System.ServiceModel.Primitives,log4net
Bastion.Client | heredado | ref:Bastion.Client.Networking,Bastion.Domain,Bastion.Logging | paq:Gum.MonoGame,Gum.Shapes.MonoGame,KernSmith.MonoGameGum,MonoGame.Content.Builder.Task,MonoGame.Framework.DesktopGL,QRCoder,log4net
Bastion.Contracts | netstandard2.0 | ref:- | paq:System.ServiceModel.Primitives
Bastion.Domain | heredado | ref:- | paq:-
Bastion.Logging | heredado | ref:- | paq:log4net
Bastion.Server.Adapters | heredado | ref:Bastion.Domain,Bastion.Server.Application | paq:MailKit,Microsoft.EntityFrameworkCore.SqlServer,log4net
Bastion.Server.Application | heredado | ref:Bastion.Domain | paq:log4net
Bastion.Server.Host | heredado | ref:Bastion.Contracts,Bastion.Logging,Bastion.Server.Adapters,Bastion.Server.Application | paq:CoreWCF.NetTcp,CoreWCF.Primitives,Microsoft.Extensions.Logging.Log4Net.AspNetCore,log4net
Bastion.Client.Tests | heredado | ref:Bastion.Client,Bastion.Client.Networking,Bastion.Contracts | paq:-
Bastion.Contracts.Tests | heredado | ref:Bastion.Contracts | paq:-
Bastion.Domain.Tests | heredado | ref:Bastion.Domain | paq:-
Bastion.Logging.Tests | heredado | ref:Bastion.Logging | paq:-
Bastion.Server.Adapters.Persistence.Tests | heredado | ref:Bastion.Server.Adapters | paq:Testcontainers.MsSql
Bastion.Server.Adapters.Tests | heredado | ref:Bastion.Server.Adapters | paq:-
Bastion.Server.Application.Tests | heredado | ref:Bastion.Server.Application | paq:-
Bastion.Server.Host.Tests | heredado | ref:Bastion.Contracts,Bastion.Server.Host | paq:System.ServiceModel.NetTcp
Bastion.Server.Integration.Tests | heredado | ref:Bastion.Server.Host | paq:Testcontainers.MsSql
# pruebas
Bastion.Client.Tests | clases=93 pruebas=1681
Bastion.Contracts.Tests | clases=1 pruebas=4
Bastion.Domain.Tests | clases=45 pruebas=527
Bastion.Logging.Tests | clases=1 pruebas=6
Bastion.Server.Adapters.Persistence.Tests | clases=6 pruebas=9
Bastion.Server.Adapters.Tests | clases=4 pruebas=15
Bastion.Server.Application.Tests | clases=44 pruebas=793
Bastion.Server.Host.Tests | clases=29 pruebas=726
Bastion.Server.Integration.Tests | clases=1 pruebas=3
# contratos
## IAccountService
LogIn(credentials,device) -> PlayerSession !InvalidCredentialsFault,AccountRestrictedFault,TwoFactorRequiredFault
CompleteLogIn(answer,device) -> PlayerSession !InvalidVerificationFault,LoginCodeRejectedFault,AccountRestrictedFault
AbandonLogIn(verificationToken,device) -> void oneway
EnterAsGuest(device) -> PlayerSession !InvalidCredentialsFault,GuestEntryRejectedFault
## IAccountSettingsService
ChangePassword(sessionToken,form) -> int !InvalidSessionFault,PasswordChangeRejectedFault,AccountRestrictedFault
ChangePreferredLanguage(sessionToken,languageCode) -> void !InvalidSessionFault,UnsupportedLanguageFault
LogOut(sessionToken) -> void !InvalidSessionFault
## ITwoFactorService
IsTwoFactorEnabled(sessionToken) -> bool !InvalidSessionFault,TwoFactorRejectedFault
StartEnablingTwoFactor(sessionToken,password) -> TwoFactorSetup !InvalidSessionFault,TwoFactorRejectedFault,AccountRestrictedFault
CompleteEnablingTwoFactor(sessionToken,answer) -> void !InvalidSessionFault,InvalidVerificationFault,TwoFactorRejectedFault,AccountRestrictedFault
AbandonEnablingTwoFactor(sessionToken,verificationToken) -> void oneway
StartDisablingTwoFactor(sessionToken,password) -> IssuedVerification !InvalidSessionFault,TwoFactorRejectedFault,AccountRestrictedFault
CompleteDisablingTwoFactor(sessionToken,answer) -> void !InvalidSessionFault,InvalidVerificationFault,TwoFactorRejectedFault,AccountRestrictedFault
AbandonDisablingTwoFactor(sessionToken,verificationToken) -> void oneway
## IChatService
SendChatMessage(sessionToken,text) -> ChatMessageReceipt !InvalidSessionFault,ChatChannelForbiddenFault,ChatMessageRejectedFault
OpenLobbyChat(sessionToken) -> LobbyChatLog !InvalidSessionFault,ChatChannelForbiddenFault
SendMatchChatMessage(sessionToken,matchId,text) -> ChatMessageReceipt !InvalidSessionFault,ChatChannelForbiddenFault,ChatMessageRejectedFault
## IFriendshipService
ListFriends(sessionToken) -> FriendList !InvalidSessionFault,FriendshipRejectedFault
SearchPlayers(sessionToken,text) -> PlayerSearchEntry[] !InvalidSessionFault,FriendshipRejectedFault
SendFriendRequest(sessionToken,friendCode) -> FriendRequestResult !InvalidSessionFault,FriendshipRejectedFault
ListFriendRequests(sessionToken) -> FriendRequestList !InvalidSessionFault,FriendshipRejectedFault
AcceptFriendRequest(sessionToken,requesterFriendCode) -> void !InvalidSessionFault,FriendshipRejectedFault
RejectFriendRequest(sessionToken,requesterFriendCode) -> void !InvalidSessionFault,FriendshipRejectedFault
CancelFriendRequest(sessionToken,recipientFriendCode) -> void !InvalidSessionFault,FriendshipRejectedFault
RemoveFriend(sessionToken,friendCode) -> void !InvalidSessionFault,FriendshipRejectedFault
## ILeaderboardService
ListLeaderboardPage(sessionToken,selection) -> LeaderboardPage !InvalidSessionFault,LeaderboardRejectedFault
SearchLeaderboardPlayers(sessionToken,searchTerm) -> LeaderboardEntry[] !InvalidSessionFault,LeaderboardRejectedFault
## IMatchHistoryService
ListMatchHistory(sessionToken,selection) -> MatchHistoryPage !InvalidSessionFault,MatchHistoryRejectedFault
## IMatchService
AbandonMatch(sessionToken,matchId) -> void !InvalidSessionFault,MatchNotJoinedFault
PreviewAbandonment(sessionToken,matchId) -> AbandonmentPreview !InvalidSessionFault,MatchNotJoinedFault
MovePawn(sessionToken,pawnMove) -> void !InvalidSessionFault,MatchNotJoinedFault,NotYourTurnFault,IllegalMoveFault
PlaceWall(sessionToken,wall) -> void !InvalidSessionFault,MatchNotJoinedFault,NotYourTurnFault,IllegalWallFault
FindOngoingMatch(sessionToken) -> OngoingMatch !InvalidSessionFault
RejoinMatch(sessionToken,matchId) -> MatchSnapshot !InvalidSessionFault,MatchNotJoinedFault
OfferDraw(sessionToken,matchId) -> void !InvalidSessionFault,MatchNotJoinedFault,DrawOfferRejectedFault
RespondToDraw(sessionToken,matchId,isAccepted) -> void !InvalidSessionFault,MatchNotJoinedFault,DrawNotPendingFault
## IMatchmakingService
StartSearch(sessionToken,options) -> void !InvalidSessionFault,SearchRejectedFault
CancelSearch(sessionToken) -> void oneway
ConfirmPresence(sessionToken) -> void oneway
## INotificationCallback
Notify(notification) -> void oneway
## IConversationService
ListConversations(sessionToken) -> ConversationEntry[] !InvalidSessionFault,ChatChannelForbiddenFault
OpenConversation(sessionToken,friendCode) -> PrivateConversationLog !InvalidSessionFault,ChatChannelForbiddenFault,ChatMessageRejectedFault
SendPrivateMessage(sessionToken,friendCode,text) -> ChatMessageReceipt !InvalidSessionFault,ChatChannelForbiddenFault,ChatMessageRejectedFault
MarkConversationRead(sessionToken,friendCode) -> void !InvalidSessionFault,ChatChannelForbiddenFault,ChatMessageRejectedFault
## IProfileService
GetEditableProfile(sessionToken) -> ProfileContent !InvalidSessionFault,ProfileRejectedFault
SaveProfile(sessionToken,profile) -> ProfileContent !InvalidSessionFault,ProfileRejectedFault
GetProfile(sessionToken,nickname) -> PlayerProfileCard !InvalidSessionFault,ProfileRejectedFault
ChangePhoto(sessionToken,photo) -> string !InvalidSessionFault,ProfileRejectedFault
RemovePhoto(sessionToken) -> void !InvalidSessionFault,ProfileRejectedFault
GetPhoto(sessionToken,nickname) -> byte[] !InvalidSessionFault,ProfileRejectedFault
## IRegistrationService
Register(form,device) -> VerificationCodeDelivery !RegistrationRejectedFault
CheckNickname(nickname) -> NicknameCheckResult
VerifyEmail(identifier,code,device) -> void !EmailVerificationRejectedFault
ResendVerificationCode(identifier,device) -> VerificationCodeDelivery !EmailVerificationRejectedFault,EmailVerificationResendThrottledFault
## IReportService
ReportPlayer(sessionToken,form) -> void !InvalidSessionFault,ReportRejectedFault
## IRoomInvitationService
InviteFriend(sessionToken,challenge) -> RoomState !InvalidSessionFault,RoomInvitationRejectedFault,RoomRejectedFault
AcceptInvitation(sessionToken,hostNickname) -> RoomState !InvalidSessionFault,RoomInvitationRejectedFault,RoomRejectedFault
DeclineInvitation(sessionToken,hostNickname) -> void !InvalidSessionFault,RoomInvitationRejectedFault
## IRoomService
CreateRoom(sessionToken,options) -> RoomState !InvalidSessionFault,RoomRejectedFault
JoinRoom(sessionToken,code) -> RoomState !InvalidSessionFault,RoomRejectedFault
SetReady(sessionToken,isReady) -> RoomState !InvalidSessionFault,RoomRejectedFault
ChangeOptions(sessionToken,options) -> RoomState !InvalidSessionFault,RoomRejectedFault
StartMatch(sessionToken) -> void !InvalidSessionFault,RoomRejectedFault
KickPlayer(sessionToken,nickname) -> RoomState !InvalidSessionFault,RoomRejectedFault
LeaveRoom(sessionToken) -> void oneway
FindOwnRoom(sessionToken) -> OwnRoomResult !InvalidSessionFault
## ISessionService
Subscribe(sessionToken) -> void !InvalidSessionFault
KeepAlive() -> void oneway
# tipos
## Bastion.Client
BastionGame C323
Program C62 | Main
## Bastion.Client.Controls
AvatarView C86
CheckField C27
CountBadge C37
HoverHint C32
IconPillButton C56
LanguagePicker C19
LoadingSpinner C53 | Activity
ModalLayer C42
NoticeBox C138
PasswordField C20
RevealToggle C51
SocialNetworkIconView C40
StepDots C92
TabButton C40
TextField C20
## Bastion.Client.Localization
ILanguagePreferenceStore I8 | LoadCultureName,SaveCultureName
ILanguageService I39 | ChangeLanguage,LoadInitialLanguage
LanguageCatalog C73 | FindByCultureName,FindClosest,FindPreferred
LanguagePreferenceStore C59 | LoadCultureName,SaveCultureName
LanguageService C173 | ChangeLanguage,LoadInitialLanguage
PlacementText C23 | Show
PlayerNameText C22 | Show
SupportedLanguage R28 | ToString
## Bastion.Client.Networking
ServerConnection C150 | Dispose
## Bastion.Client.Networking.Accounts
AccountContractTranslator C174 | ToAnswer,ToPendingVerification,ToServiceCallException,ToSetup
AccountRestrictedException C19
AccountRestriction E10 | Locked,Pending,Suspended,Banned,TooManyAttempts
InvalidVerificationException C29
LoggedInSession C25
PendingVerification R18
## Bastion.Client.Networking.Accounts.Login
AccountClient C110 | AbandonLogIn,CompleteLogIn,EnterAsGuest,LogIn
GuestEntryRejectedException C18
IAccountClient I12 | AbandonLogIn,CompleteLogIn,EnterAsGuest,LogIn
InvalidCredentialsException C29
LoginCodeRejectedException C19
LoginCodeRejection E8 | WrongCode,AttemptsExhausted,CodeAlreadyUsed
LoginCredentials C19
TwoFactorRequiredException C17
## Bastion.Client.Networking.Accounts.Settings
AccountSettingsClient C82 | ChangePassword,ChangePreferredLanguage,LogOut
IAccountSettingsClient I10 | ChangePassword,ChangePreferredLanguage,LogOut
PasswordChangeRejectedException C16
PasswordChangeRejection E9 | WrongPassword,SamePassword,PolicyNotMet,GuestAccount
## Bastion.Client.Networking.Accounts.TwoFactor
AuthenticatorSetup R23
ITwoFactorClient I18 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteEnablingTwoFactor,IsTwoFactorEnabled,StartDisablingTwoFactor,StartEnablingTwoFactor
TwoFactorClient C131 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteEnablingTwoFactor,IsTwoFactorEnabled,StartDisablingTwoFactor,StartEnablingTwoFactor
TwoFactorRejectedException C19
TwoFactorRejection E12 | WrongCode,AttemptsExhausted,CodeAlreadyUsed,WrongPassword,AlreadyEnabled,AlreadyDisabled,GuestAccount
## Bastion.Client.Networking.Channels
ChannelLifecycle C122 | ApplyCertificateValidation,CallAndClose,CloseOrAbort,CreateAddress,CreateBinding,CreateLargeMessageBinding
ConnectionLostException C29
DeviceIdentity C27 | GetClientVersion,GetFingerprint
IServiceChannel I11 | Call
ISessionChannelFactory I8 | CreateChannel
ServerAddress C57 | Create,GetCertificateThumbprint
ServerErrorException C29
ServerUnreachableException C29
ServiceChannel C52 | Call,Dispose
ServiceFailureTranslator C23 | ToServiceCallException
SessionChannelFactory C33 | CreateChannel,Dispose
ThumbprintX509CertificateValidator C40 | Validate
## Bastion.Client.Networking.Chat
ChatAuthor R18
ChatChannelForbiddenException C29
ChatClient C96 | OpenLobbyChat,SendLobbyChatMessage,SendMatchChatMessage
ChatContractTranslator C74 | ToChatMessage,ToMessageRejectedException,ToRejection,ToTranscript
ChatMessage R22
ChatMessageRejectedException C19
ChatMuteStatus R5
ChatRejection E11 | InvalidMessage,Muted,BannedTerm,TooFast,NotFriends,PlayerNotFound
IChatClient I18 | OpenLobbyChat,SendLobbyChatMessage,SendMatchChatMessage
LobbyChatTranscript R23
## Bastion.Client.Networking.Friends
FoundPlayer R18
FriendClient C143 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,ListFriends,RejectFriendRequest,RemoveFriend,SearchPlayers,SendFriendRequest
FriendContractTranslator C155 | ToFoundPlayers,ToFriendListing,ToFriendRequestListing,ToListedFriend,ToOutcome,ToPendingRequest,ToPlayerTag,ToRejection,ToRelationship
FriendListing R23
FriendPresence E7 | Connected,Disconnected
FriendRelationship E10 | None,RequestSent,RequestReceived,AlreadyFriends,OwnAccount
FriendRequestListing R26
FriendRequestOutcome E7 | RequestSent,FriendshipStarted
FriendshipRejectedException C16
FriendshipRejection E14 | PlayerNotFound,OwnAccount,AlreadyFriends,RequestAlreadySent,FriendLimitReached,RecipientFriendLimitReached,RequestNotFound,NotFriends,GuestAccount
IFriendClient I22 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,ListFriends,RejectFriendRequest,RemoveFriend,SearchPlayers,SendFriendRequest
ListedFriend R21
PendingFriendRequest R21
PlayerTag R19
## Bastion.Client.Networking.MatchHistory
HistoryEndFilter E10 | Any,Goal,Timeout,Draw,Abandonment
HistoryLineup R21
HistoryMatch R23
HistoryModeFilter E9 | Any,Classic,FourPlayers,Quick
HistoryOutcome R14
HistoryPage R22
HistoryResult E8 | Won,Lost,Draw
IMatchHistoryClient I6 | ListMatchHistory
MatchHistoryClient C58 | ListMatchHistory
MatchHistoryContractTranslator C125 | ToHistoryPage,ToMatchHistorySelection,ToRejection
MatchHistoryQuery R3
MatchHistoryRejectedException C16
MatchHistoryRejection E7 | InvalidSelection,GuestAccount
MatchPeriod R8
## Bastion.Client.Networking.Matches
IMatchClient I45 | AbandonMatch,FindOngoingMatch,MovePawn,OfferDraw,PlaceWall,PreviewAbandonment,RejoinMatch,RespondToDraw
MatchClient C208 | AbandonMatch,FindOngoingMatch,MovePawn,OfferDraw,PlaceWall,PreviewAbandonment,RejoinMatch,RespondToDraw
MatchContractTranslator C211 | ToDrawOfferRejectedException,ToEndedMatchReason,ToIllegalWallException,ToMatchEndedEventArgs,ToParticipationEndedEventArgs,ToPawnMove,ToPlacedOrientation,ToPreviewedAbandonment,ToWallPlacement
MatchNotJoinedException C29
PreviewedAbandonment R14
## Bastion.Client.Networking.Matches.Closure
EndedMatchReason E11 | Goal,Timeout,Resignation,Draw,Abandonment,Disconnection
PlayerStanding R18
StandingResult E9 | StillPlaying,Won,Lost,Draw
## Bastion.Client.Networking.Matches.Connection
FoundOngoingMatch R8
MatchSnapshotTranslator C104 | ToOngoingMatch,ToRejoinedMatch
RejoinedMatch R29
RejoinedMove R16
RejoinedPlayer R20
## Bastion.Client.Networking.Matches.Draws
DrawNotPendingException C29
DrawOfferRefusal E8 | NotTwoPlayers,AlreadyOffered,TooSoon
DrawOfferRejectedException C19
## Bastion.Client.Networking.Matches.Moves
ChosenPawnMove R21
ChosenWall R12
IllegalMoveException C29
IllegalWallException C19
NotYourTurnException C22
PlacedWallOrientation E7 | Horizontal,Vertical
WallPlacementRejection E9 | NoWallsLeft,OutOfBoard,GrooveTaken,WouldBlockPlayer
## Bastion.Client.Networking.Matchmaking
FoundMatchFormat R3
FoundMatchParticipant R24
IMatchmakingClient I21 | CancelSearch,ConfirmPresence,StartSearch
MatchmakingClient C133 | CancelSearch,ConfirmPresence,StartSearch
RankedGameMode E8 | Classic,FourPlayers,Quick
RankedSearchChoice R14
SearchEndReason E8 | Cancelled,PresenceExpired,MatchCreationFailed
SearchRejectedException C16
SearchRejection E10 | NotificationsUnavailable,UnfinishedMatch,InRoom,GuestAccount,InvalidChoice
## Bastion.Client.Networking.Notifications
INotificationClient I65 | Connect,Disconnect
NotificationCallback C547 | Notify
NotificationClient C345 | Connect,Disconnect,Dispose
SanctionAppliedEventArgs C17
## Bastion.Client.Networking.Notifications.Chat
ChatMessagePostedEventArgs C16
MatchChatMessagePostedEventArgs C19
PrivateMessagePostedEventArgs C21
## Bastion.Client.Networking.Notifications.Friends
FriendPresenceChangedEventArgs C19
FriendshipRequestedEventArgs C16
FriendshipStartedEventArgs C16
## Bastion.Client.Networking.Notifications.Matches
DrawEventArgs C10
MatchEndedEventArgs C22
OpponentConnectionEventArgs C10
ParticipationEndedEventArgs C28
PawnMovedEventArgs C18
WallPlacedEventArgs C23
## Bastion.Client.Networking.Notifications.Matchmaking
MatchFoundEventArgs C24
PresenceRequestedEventArgs C13
SearchEndedEventArgs C14
## Bastion.Client.Networking.Notifications.Rooms
RoomClosedEventArgs C19
RoomInvitationEndedEventArgs C23
RoomInvitationStartedEventArgs C23
RoomUpdatedEventArgs C16
## Bastion.Client.Networking.PrivateChat
ConversationClient C107 | ListConversations,MarkConversationRead,OpenConversation,SendMessage
ConversationContact R19
ConversationContractTranslator C66 | ToPreviews,ToPrivateMessage,ToSender,ToTranscript
ConversationPreview R22
ConversationTranscript R28
IConversationClient I15 | ListConversations,MarkConversationRead,OpenConversation,SendMessage
PrivateMessage R21
## Bastion.Client.Networking.Profiles
EditableProfile R21
HeadToHead R17
IProfileClient I16 | ChangePhoto,GetEditableProfile,GetPhoto,GetProfile,RemovePhoto,SaveProfile
MatchTally R3
ModeRecord R22
PlayerAvatar R24
PlayerProfile R25
ProfileClient C104 | ChangePhoto,GetEditableProfile,GetPhoto,GetProfile,RemovePhoto,SaveProfile
ProfileContractTranslator C129 | ToEditableProfile,ToPlayerProfile,ToProfileContent,ToServiceCallException
ProfileOwner R27
ProfileRejectedException C24
ProfileRejection E12 | GuestAccount,UnknownIcon,TooManyLinks,InvalidLinks,PlayerNotFound,InvalidPhoto,NoPhoto
ProfileShowcase R20
SharedMatch R24
SharedMatchResult E8 | ViewerWon,ShownPlayerWon,Draw
SharedRecord R22
## Bastion.Client.Networking.Ranking
EloSummary R3
ILeaderboardClient I10 | ListLeaderboardPage,SearchLeaderboardPlayers
LeaderboardClient C72 | ListLeaderboardPage,SearchLeaderboardPlayers
LeaderboardContractTranslator C152 | ToLeaderboardSearchTerm,ToLeaderboardSelection,ToRankingEntries,ToRankingGameMode,ToRankingPage,ToRejection
RankingEntry R31
RankingGameMode E8 | Classic,FourPlayers,Quick
RankingPage R24
RankingPaging R3
RankingRejectedException C16
RankingRejection E8 | GuestAccount,MissingQuery,GameModeUnavailable
RankingScope E7 | Global,Friends
RankingSearchTerm R18
RankingSelection R3
## Bastion.Client.Networking.Registrations
AccountRegistration C20
AnswerField E11 | PreferredLanguage,BirthDate,Nickname,Email,Password,TermsLanguage
EmailVerificationRejectedException C16
EmailVerificationRejection E7 | Invalid,Expired
EmailVerificationResendThrottledException C16
IRegistrationClient I12 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
NicknameAvailability E9 | Available,Invalid,NotAllowed,InUse
NicknameCheck R10
RegistrationClient C134 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
RegistrationContractTranslator C167 | ToCheck,ToDelivery,ToEmailVerificationRejection,ToForm,ToRejection
RegistrationProblem E10 | InvalidData,NicknameNotAllowed,NicknameInUse,EmailInUse,OutdatedTerms
RegistrationRejectedException C17
RegistrationRejection R14
VerificationCodeDelivery E7 | Sent,NotSent
## Bastion.Client.Networking.Reports
IReportClient I6 | ReportPlayer
ReportClient C50 | ReportPlayer
ReportContractTranslator C63 | ToPlayerReportForm,ToRejection
ReportRejectedException C19
ReportRejection E11 | GuestAccount,InvalidTarget,InvalidReason,InvalidDescription,Duplicate,Throttled
ReportRequest R14
ReportedConduct E10 | OffensiveLanguage,Harassment,InappropriateName,Cheating,UnsportsmanlikeConduct
SanctionReach E7 | Chat,Account
## Bastion.Client.Networking.Rooms
IRoomClient I29 | ChangeOptions,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
IRoomInvitationClient I17 | AcceptInvitation,DeclineInvitation,InviteFriend
InvitationEndReason E8 | Declined,Expired,Withdrawn
InvitationRejectedException C19
InvitationRejection E13 | GuestAccount,NotFriends,FriendOffline,FriendInMatch,FriendSearchingMatch,FriendInRoom,AlreadyInvited,NoLongerValid
OwnRoom C56 | CreateInRoom,CreateOutsideRoom,GetRoom
PrivateRoom R16
PrivateRoomGameMode E8 | Classic,FourPlayers,Quick
PrivateRoomInvitee R10
PrivateRoomMember R16
PrivateRoomOptions R3
RoomClient C158 | ChangeOptions,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
RoomCloseReason E7 | HostLeft,Kicked
RoomContractTranslator C163 | ToCloseReason,ToOwnRoom,ToPrivateRoom,ToPrivateRoomOptions,ToRejection,ToRoomOptions
RoomInvitationClient C125 | AcceptInvitation,DeclineInvitation,InviteFriend
RoomInvitationContractTranslator C88 | ToEndedEventArgs,ToFriendChallenge,ToRejection,ToStartedEventArgs
RoomRejectedException C19
RoomRejection E21 | NotificationsUnavailable,UnfinishedMatch,SearchingMatch,InRoom,InvalidOptions,RoomNotFound,RoomFull,Kicked,TooManyAttempts,TooManyPlayers,NotInRoom,NotHost,NotReadyToStart,MatchStarted,HostNotKickable,GuestAccount
## Bastion.Client.Networking.Sessions
InvalidSessionException C29
## Bastion.Client.Platform
Clipboard C29 | CopyText
JpegOrientationReader C131 | ReadOrientation
PhotoSquareSampler C158 | SampleRoundSquare
ProfilePhotoPreparer C129 | Prepare
ScreenHost C76 | ShowScreen
SourcePixels R12
SystemWebBrowser C20 | Open
WindowPhotoDropSource C39 | Dispose
## Bastion.Client.Screens
BadgeText C16 | FormatCount
ChoiceDialogView C38 | AddChoice
ConnectionBadge C78
DialogCard C50
IClipboard I8 | CopyText
IDismissibleScreen I6 | DismissTopmost
INavigator I19 | ShowEmailVerification,ShowLogin,ShowLoginAfterVerification,ShowLoginCode,ShowMainMenu,ShowRegistration
IPhotoDropSource I8
IPhotoPreparer I6 | Prepare
IScreenHost I6 | ShowScreen
IWebBrowser I8 | Open
InverseBooleanConverter C18 | Convert,ConvertBack
Navigator C515 | DismissTopmost,Dispose,OpenMatchExitConfirmation,ShouldHoldGameExit,ShowEmailVerification,ShowLogin,ShowLoginAfterVerification,ShowLoginCode,ShowMainMenu,ShowRegistration
NoticeTone E9 | None,Error,Warning,Success
OneWayCall C33 | RunQuietly
PhotoDefect E9 | None,UnsupportedFile,TooLarge,Unreadable
PhotoDroppedEventArgs C15
PlayerNameConverter C23 | Convert,ConvertBack
PreparedPhoto R37 | Ready,Rejected
SceneBackdrop E8 | None,Entrance,MainMenu
ScreenView C35
UiThread C20 | Run
ViewFactory C352 | CenterHorizontally,CenterVertically,ClearRows,CreateBoundButton,CreateBoundLabel,CreateBoundNotice,CreateBoundPlayerNameLabel,CreateBoundUntranslatedButton,CreateBoundUntranslatedLabel,CreateButton,CreateCenteredLines,CreateCloseButton,CreateLabel,CreateLoadFailure,+10
## Bastion.Client.Screens.Login
LoginCodeView C177
LoginCodeViewModel C277 | Cancel,Verify
LoginView C317
LoginViewModel C508 | AskToEnterAsGuest,CancelGuestEntry,CloseDialog,ConfirmGuestEntry,LogIn,OpenRegistration,RetryLogIn,ShowAccountVerified,ShowSanction,ShowSessionEnded
ServerFailureDialogView C70
## Bastion.Client.Screens.MainMenu
FindMatchButton C171
ISearchChoiceStore I10 | LoadChoice,SaveChoice
MainMenuView C980 | DismissTopmost
MainMenuViewModel C319 | ConnectNotifications,Dispose,ReturnToOngoingMatch
MatchResumedEventArgs C16
MatchSearchPanel C142
MatchSearchStage E8 | Idle,Searching,MatchFound
MatchSearchViewModel C440 | CancelSearch,ConfirmChoice,ConfirmPresence,Dispose,OpenChoice,RefreshChoiceText,StartSearch
PresenceDialogView C45
RankedModes C85 | Describe,FormatChoice,ParseChoice,ToRankedMode,ToRoomMode
ReturningToMatchOverlay C33
SearchChoiceSheetView C89
SearchChoiceSheetViewModel C90 | Close,GetChoice,Open,SelectClock,SelectMode
SearchChoiceStore C83 | LoadChoice,SaveChoice
## Bastion.Client.Screens.MainMenu.Chat
ChatChannelListView C168
ChatComposerViewModel C124
ChatPane E8 | List,Global,Private
ChatRejectionText C51 | Describe,DescribeInvalidMessage,DescribeMuteStatus
ChatTabView C34
ChatTabViewModel C328 | Dispose,Load,LoadConversations,OpenGlobal,OpenPrivate,RefreshPresence
ChatTimeText C86 | DescribeDay,DescribeLastActivity,FormatMoment,FormatTime,GetLocalDay,GetLocalToday
ConversationPartFactory C162 | CreateComposer,CreateGlobalChannelDetail,CreateGlobalChannelTitle,CreateHeader,CreateInputRow,CreateLoadFailure,CreateMessageList,CreateNoticeLabel,CreateWrappedLabel,ScrollToLatest
ConversationPresence R24 | CreateForNonFriend
ConversationRowView C106
ConversationRowViewModel C68 | ShowMessage,UpdateUnread
IFriendDirectory I6 | GetPresence
MessageRowViewModel C75 | Confirm,Fail
ModeratedChatViewModel C111 | ShowChatSanction
PartnerPresence E8 | NotFriend,Connected,Disconnected
## Bastion.Client.Screens.MainMenu.Chat.LobbyChat
ChatMessageRowView C121 | CreateReportableTemplate,CreateTemplate
ChatMessageRowViewModel C36 | CreatePending
LobbyChatView C154
LobbyChatViewModel C222 | CloseConversation,Dispose,LoadChannel,OpenConversation,SendMessage,UpdateReadingPosition
## Bastion.Client.Screens.MainMenu.Chat.PrivateChat
PrivateConversationView C151
PrivateConversationViewModel C383 | AddPartnerMessage,ApplyPresence,Close,IsShowing,Load,Open,SendMessage
PrivateMessageRowView C131 | CreateTemplate
PrivateMessageRowViewModel C40 | CreatePending,HasDayLabel
PrivateMessageSentEventArgs C21
## Bastion.Client.Screens.MainMenu.Friends
FriendCodeFooter C50
FriendRejectionText C31 | Describe
FriendsPanel C186
FriendsPanelViewModel C461 | Close,CloseAddFriend,CopyOwnCode,Dispose,GetPresence,LoadAll,LoadFriends,Open,OpenAddFriend,SelectTab
FriendsTab E8 | Friends,Requests,Chat
## Bastion.Client.Screens.MainMenu.Friends.Requests
FriendRequestRowView C121
FriendRequestRowViewModel C52
FriendRequestToast C100
FriendRequestsView C100
FriendRequestsViewModel C391 | Accept,AcceptToast,AddReceivedRequest,Cancel,LoadRequests,Reject,RejectToast,ShowReceived,ShowSent
## Bastion.Client.Screens.MainMenu.Friends.Roster
ChallengeRequestedEventArgs C16
FriendActionsMenu C116
FriendActionsViewModel C237 | AskRemoval,CloseAll,ConfirmRemoval,OpenMenu,OpenRemoval,RequestChallenge,RequestMessage,RequestProfile
FriendListView C154
FriendRemovedEventArgs C15
FriendRowView C94
FriendRowViewModel C29
LastSeenText C44 | DescribeLastSeen
MessageRequestedEventArgs C16
RemoveFriendDialogView C96
## Bastion.Client.Screens.MainMenu.Friends.Search
AddFriendView C120
AddFriendViewModel C217 | Reset,SearchPlayers,SendRequest
FoundPlayerRowView C72
FoundPlayerRowViewModel C66 | ApplyOutcome,MarkRequestSent
## Bastion.Client.Screens.MainMenu.History
HistoryEmptyState E8 | None,NoMatches,NoFilteredMatches
HistoryText C109 | DescribeDetail,DescribeElo,DescribeEnd,DescribeMode,DescribeResult,DescribeRivals
MatchHistoryPanel C318
MatchHistoryRowView C102 | CreateTemplate
MatchHistoryRowViewModel C39
MatchHistoryViewModel C356 | ClearFilters,Close,GoToNextPage,GoToPreviousPage,Open,Reload,ReloadAfterReconnection,SelectEndReason,SelectGameMode
## Bastion.Client.Screens.MainMenu.HowToPlay
HowToPlayCardFactory C79 | Create
HowToPlayLesson R5
HowToPlayLessons C105
HowToPlayPage R5
HowToPlayPanel C351
HowToPlayPictureView C44
HowToPlayText C42 | DescribeLessonNumber,DescribeNextLesson,DescribePageCount,DescribePageNumber
HowToPlayViewModel C209 | Close,GoBack,GoForward,GoToPreviousPage,Open,OpenLesson,ShowCatalog
## Bastion.Client.Screens.MainMenu.Leaderboard
LeaderboardPanel C410
LeaderboardRowView C138 | CreateTemplate
LeaderboardRowViewModel C125 | CreatePending,ShowPhoto
LeaderboardViewModel C440 | ClearSearch,Close,GoToNextPage,GoToPreviousPage,Open,Reload,ReloadAfterReconnection,RequestProfile,Search,SelectGameMode,SelectScope
## Bastion.Client.Screens.MainMenu.Profile
FriendRemovalRequestedEventArgs C16
LinkChipViewModel C104 | Hide,Show
ModeTileViewModel C83 | Hide,Show
OpenLinkDialogView C76
OpenLinkDialogViewModel C88 | Ask,Close,Confirm
OwnAvatarViewModel C106 | Load
PlayerCardActionsViewModel C226 | AcceptRequest,AddFriend,Hide,RequestChallenge,RequestRemoval,Show
PlayerCardView C523
PlayerCardViewModel C496 | Close,EditProfile,Open,OpenFor,Reload
ProfilePhotoCache C78 | ReadPhoto
ProfileRequestedEventArgs C15
SharedMatchRowViewModel C82 | Hide,Show
## Bastion.Client.Screens.MainMenu.Rooms
JoinRoomDialogView C154
JoinRoomDialogViewModel C168 | AcceptCode,Close,Dispose,Open,ShowError,ShowRejection
KickPlayerDialogView C66
PrivateRoomModes C67 | FindMode,GetBoardSize,GetName,GetProposedWalls,GetSeatCount
PrivateRoomPanel C426
PrivateRoomViewModel C976 | AskToKick,CancelKick,ChallengeFriend,CloseOpenDialog,ConfirmKick,ConfirmSheet,CopyCode,DismissNotice,DismissSettingsNotice,Dispose,JoinWithCode,Leave,OpenChangeSheet,OpenCreateSheet,+4
RoomChip C36 | Create
RoomCodeBoxes C75 | HighlightBox,ShowCode
RoomNoticeStrip C52
RoomRejectionText C41 | Describe,DescribeJoin
RoomSeatCard C282
RoomSeatViewModel C165 | ShowFree,ShowInvitee,ShowMember,ShowPhoto
## Bastion.Client.Screens.MainMenu.Rooms.Invitations
InvitationAcceptedEventArgs C16
ReceivedInvitation R6
RoomInvitationRejectionText C40 | CountWholeSeconds,Describe
RoomInvitationToast C122
RoomInvitationViewModel C368 | Accept,Decline,Dispose
## Bastion.Client.Screens.MainMenu.Rooms.Settings
OptionCardFactory C104 | CreateClockButton,CreateModeCard,CreateRow
RoomClockOptionViewModel C27
RoomModeOptionViewModel C58 | ShowMemberCount
RoomSettingsSheetView C222
RoomSettingsSheetViewModel C272 | Close,DecreaseWalls,GetOptions,IncreaseWalls,OpenToChallenge,OpenToCreate,OpenToEdit,SelectClock,SelectMode,ShowError
RoomSheetPurpose E8 | Create,Edit,Challenge
## Bastion.Client.Screens.MainMenu.Security
TwoFactorSettingsDialogView C236
TwoFactorSettingsStep E8 | Overview,Password,Code
TwoFactorSettingsViewModel C507 | BeginChange,Cancel,Close,ConfirmCode,ConfirmPassword,Dispose,Open
## Bastion.Client.Screens.MainMenu.Settings
IconChoiceViewModel C22
LanguageSettingsViewModel C118 | ChangeLanguage,Refresh
LinkSlotViewModel C44
PasswordChangeDialogView C198
PasswordChangeViewModel C340 | Cancel,Close,Open,Save
PasswordChangedEventArgs C13
PhotoChange E8 | None,NewPhoto,Removal
ProfileEditDialogView C403
ProfileEditViewModel C493 | AddLink,Cancel,Close,Discard,KeepEditing,Open,RemoveLink,RemovePhoto,Save,SelectIcon
ProfilePhotoViewModel C214 | DiscardChanges,SaveChanges,ShowSavedPhoto,StartListening,StopListening,UseIcon,UsePhotoFile
SettingsPanel C437
SettingsSection E7 | Account,Language
SettingsViewModel C308 | AskToLogOut,BeginTwoFactorChange,CancelLogOut,Close,CloseOpenDialog,ConfirmLogOut,Dispose,Open,OpenPasswordChange,OpenProfileEdit,SelectSection
## Bastion.Client.Screens.Matches
BoardPawn R20
JoinedMatch R50 | FindOwnParticipant,GetBoardSize,GetOwnTurnOrder,IsJoinedMatch,IsOwnParticipant
JoinedMatchViewModelSet R45
MatchChatPanel C97
MatchChatViewModel C162 | Dispose,SendMessage
MatchPlayViewModel C713 | ApplyRejoinedMatch,BuildBoard,CanPlaceWall,ClearSelection,DescribeWallRejection,Dispose,GetRemainingClock,GetRemainingWalls,GoOffline,IsWallTurn,PlaceWall,SelectSquare
MatchPlayerViewModel C174 | HideTurn,MarkLeft,ShowClock,ShowConnection,ShowDrawOffer,ShowTurn,ShowWalls
MatchPlayersPanel C207
MatchRejoinedEventArgs C16
MatchScreenText C59 | FormatClock,FormatElapsed,FormatElo,FormatMode,FormatWallCount
MatchView C268 | DismissTopmost
MatchViewModel C298 | Dispose,FollowConnection,FollowDraw,OpenExitConfirmation
## Bastion.Client.Screens.Matches.Abandonment
AbandonConfirmDialogView C117
AbandonmentPreviewTone E8 | Waiting,Loss,Information
AbandonmentText C70 | DescribeConsequence,DescribePendingConsequence,FormatEloChange
MatchAbandonmentViewModel C375 | AbandonMatch,CancelConfirmation,ConfirmAbandonment,Dispose,OpenConfirmation,OpenExitConfirmation
PlayerLeftEventArgs C19
## Bastion.Client.Screens.Matches.Closure
MatchEndDialogView C260
MatchEndRow R16
MatchEndText C180 | DescribeDisconnectionVerdict,DescribeMatchGoesOn,DescribeOwnReason,DescribeResult,DescribeRivalReason,DescribeTitle,FormatEloChange,FormatEloTransition,FormatPlace,FormatSummary
MatchEndViewModel C304 | Dispose,FollowConnection,RequestReturnToMenu,RequestSearchAgain
## Bastion.Client.Screens.Matches.Connection
ConnectionToast C56
ConnectionToastTone E7 | Success,Information
LostConnectionOverlay C30
MatchConnectionViewModel C524 | Dispose,GetTimeAway,GoToMenu,IsAway,ReconnectNow,TrackRejoinedPlayers,WasAwayAtEnd
MatchTakenOverDialogView C34
RivalAwayCard C115
## Bastion.Client.Screens.Matches.Draws
DrawOfferCard C107
DrawToast C38
MatchDrawViewModel C464 | AcceptDraw,Dispose,OfferDraw,RejectDraw
## Bastion.Client.Screens.Matches.Scene
BoardScene C315 | Dispose,Draw,FindGrooveUnderCursor,FindSquareUnderCursor
BoardSceneLayout C157 | FindCoordinates,FindGroove,GetCameraPosition,GetCellCenter,GetGoalMeshName,GetWallTransform,IsGoalMesh
BoxFace R5
EntranceScene C211 | Dispose,Draw,DrawStill
FloatingPiece R5
SceneCamera R5
SceneModel C84 | DrawMesh,TintMesh
SceneModelCatalog C33
WallMesh C68 | Draw
## Bastion.Client.Screens.Matches.Versus
VersusPlayer C45 | ShowPhoto
VersusView C115
VersusViewModel C154 | Dispose,ShowPhotos,SkipCountdown
## Bastion.Client.Screens.Matches.Walls
MatchWallTranslator C46 | ToPlacedWallOrientation,ToRejectionReason,ToWallOrientation
WallControlsPanel C108
WallPlacementViewModel C210 | Cancel,ChooseGroove,ClearHover,Confirm,Dispose,HoverGroove,Rotate,Start
WallRejectionText C29 | Describe
## Bastion.Client.Screens.Registration
EmailVerificationView C232 | DismissTopmost
EmailVerificationViewModel C376 | CloseDialog,ResendCode,RetryRequest,Verify,VerifyLater
PendingAccount C19
RegistrationStep E11 | BirthDate,Nickname,Email,Password,Terms,Review
RegistrationView C706 | DismissTopmost
RegistrationViewModel C941 | AskToDiscardRegistration,ChangeAnswer,CloseEmailInUseDialog,CloseOpenDialog,CloseServerFailureDialog,CreateAccount,DiscardRegistration,GoBack,GoForward,KeepEditing,LogInInstead,PickNicknameSuggestion,RetryCreateAccount,ShowLoginAfterUnderAge,+1
## Bastion.Client.Screens.Reports
ReportDialogView C237
ReportDialogViewModel C361 | AcknowledgeAnswer,Close,OpenFromFriends,OpenFromLobbyChat,OpenFromMatch,OpenFromProfile,OpenFromRoom,SelectReason,Send
ReportEvidence R3
ReportReasonOptionViewModel C30
## Bastion.Client.Theme
AvatarTextures C99 | GetIcon,GetPhoto,Initialize
ButtonLook R38
ButtonLookCatalog C81
ButtonSkin C127 | CreateAndAttach,ShowState
CardSkin C42 | Apply
CheckBoxSkin C112 | CreateAndAttach,ShowState
DialogMetrics C17
EntranceArt C49 | CreateLogo,Initialize
EntranceBackdrop C47 | Apply
EntranceMetrics C8
FieldSkin C101 | CreateAndAttach,ShowState
FontCatalog C9
HowToPlayArt C37 | GetPicture,Initialize
HowToPlayPicture E16 | GoalRow,OneStep,WallGroove,StandingWall,CrossedWalls,Jump,TrappedPawn,StepCount,Detour,WallSupply,FourPlayers
IconCatalog C104 | GetSocialNetwork,Initialize
InteractionStates E14 | None,Hovered,Pressed,Focused,Disabled,Checked
InteractiveSkin C74 | ShowState
MenuBackdrop C47 | Apply
Palette C150 | GetPawnColor
PanelMetrics C17
PickerSkin C107 | CreateAndAttach,ShowState
QrCodeTextureFactory C56 | Create,Initialize
RecentPhotoCache C66 | GetPhoto
ScreenMetrics C10
ScrollBarSkin C27 | ApplyTo
ShapeFactory C107 | CreateAvatar,CreateCircle,CreateHalo,CreateRaisedSurface,CreateRounded,HideDefaultParts,InsertBehindContent
SkinState C22 | Show
TextStyle R53 | ApplyTo,CreateFixedWidthLabel
TextStyleCatalog C218
TextureFiles C17 | Load
ThemeInitializer C44 | Initialize
## Bastion.Contracts
EndpointCatalog C51 | CreateAddress,IsRegisteredPort
## Bastion.Contracts.Accounts
AccountRestrictedFault C13
AuthenticatorAnswer C13
InvalidVerificationFault C6
RestrictionReason E22 | Locked,Pending,Suspended,Banned,TooManyAttempts
## Bastion.Contracts.Accounts.Login
ClientDevice C13
GuestEntryRejectedFault C10
IAccountService I99 | AbandonLogIn,CompleteLogIn,EnterAsGuest,LogIn
InvalidCredentialsFault C6
LoginCodeRejectedFault C13
LoginCodeRejectionReason E16 | WrongCode,AttemptsExhausted,CodeAlreadyUsed
PlayerCredentials C13
PlayerSession C19
TwoFactorRequiredFault C14
## Bastion.Contracts.Accounts.Settings
IAccountSettingsService I70 | ChangePassword,ChangePreferredLanguage,LogOut
PasswordChangeForm C13
PasswordChangeRejectedFault C10
PasswordChangeRejectionReason E19 | WrongPassword,SamePassword,PolicyNotMet,GuestAccount
UnsupportedLanguageFault C6
## Bastion.Contracts.Accounts.TwoFactor
ITwoFactorService I156 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteEnablingTwoFactor,IsTwoFactorEnabled,StartDisablingTwoFactor,StartEnablingTwoFactor
IssuedVerification C14
TwoFactorRejectedFault C13
TwoFactorRejectionReason E28 | WrongCode,AttemptsExhausted,CodeAlreadyUsed,WrongPassword,AlreadyEnabled,AlreadyDisabled,GuestAccount
TwoFactorSetup C20
## Bastion.Contracts.Chat
ChatChannelForbiddenFault C6
ChatMessageReceipt C14
ChatMessageRejectedFault C14
ChatRejectionReason E25 | InvalidMessage,Muted,BannedTerm,TooFast,NotFriends,PlayerNotFound
IChatService I78 | OpenLobbyChat,SendChatMessage,SendMatchChatMessage
LobbyChatLog C20
LobbyChatMessage C23
## Bastion.Contracts.Friends
FriendList C17
FriendListEntry C20
FriendRequestEntry C20
FriendRequestList C17
FriendRequestResult E13 | RequestSent,FriendshipStarted
FriendshipRejectedFault C10
FriendshipRejectionReason E34 | PlayerNotFound,OwnAccount,AlreadyFriends,RequestAlreadySent,FriendLimitReached,RecipientFriendLimitReached,RequestNotFound,NotFriends,GuestAccount
IFriendshipService I161 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,ListFriends,RejectFriendRequest,RemoveFriend,SearchPlayers,SendFriendRequest
PlayerRelationship E22 | NotRelated,RequestSent,RequestReceived,Friends,Self
PlayerSearchEntry C16
PresenceState E13 | Connected,Disconnected
## Bastion.Contracts.Leaderboards
ILeaderboardService I65 | ListLeaderboardPage,SearchLeaderboardPlayers
LeaderboardEntry C30
LeaderboardGameMode E16 | Classic,FourPlayers,Quick
LeaderboardPage C22
LeaderboardRejectedFault C10
LeaderboardRejectionReason E16 | GuestAccount,MissingQuery,GameModeUnavailable
LeaderboardScope E13 | Global,Friends
LeaderboardSearchTerm C13
LeaderboardSelection C16
## Bastion.Contracts.MatchHistory
IMatchHistoryService I31 | ListMatchHistory
MatchHistoryEndFilter E22 | Any,Goal,Timeout,Draw,Abandonment
MatchHistoryEntry C42
MatchHistoryModeFilter E19 | Any,Classic,FourPlayers,Quick
MatchHistoryPage C16
MatchHistoryRejectedFault C10
MatchHistoryRejectionReason E13 | InvalidSelection,GuestAccount
MatchHistoryRival C13
MatchHistorySelection C16
## Bastion.Contracts.Matches
AbandonmentPreview C22
DrawNotPendingFault C6
DrawOfferRejectedFault C13
DrawOfferRejectionReason E16 | NotTwoPlayers,AlreadyOffered,TooSoon
IMatchService I216 | AbandonMatch,FindOngoingMatch,MovePawn,OfferDraw,PlaceWall,PreviewAbandonment,RejoinMatch,RespondToDraw
IllegalMoveFault C6
IllegalWallFault C13
MatchEndReason E25 | Goal,Timeout,Resignation,Draw,Abandonment,Disconnection
MatchNotJoinedFault C6
MatchSnapshot C47
NotYourTurnFault C13
OngoingMatch C13
ParticipationResult E16 | Won,Lost,Draw
PawnMove C16
SnapshotMove C22
SnapshotPlayer C34
WallOrientation E13 | Horizontal,Vertical
WallPlacement C19
WallRejectionReason E19 | NoWallsLeft,OutOfBoard,GrooveTaken,WouldBlockPlayer
## Bastion.Contracts.Matchmaking
IMatchmakingService I47 | CancelSearch,ConfirmPresence,StartSearch
SearchGameMode E16 | Classic,FourPlayers,Quick
SearchOptions C13
SearchRejectedFault C10
SearchRejectionReason E22 | NotificationsUnavailable,UnfinishedMatch,InRoom,GuestAccount,InvalidOptions
## Bastion.Contracts.Notifications
INotificationCallback I18 | Notify
Notification C40
SanctionAppliedNotification C14
SanctionAppliedScope E13 | Chat,Account
## Bastion.Contracts.Notifications.Chat
ChatMessageNotification C16
MatchChatMessageNotification C19
PrivateMessageNotification C19
## Bastion.Contracts.Notifications.Friends
FriendPresenceNotification C21
FriendRequestNotification C17
FriendshipStartedNotification C13
## Bastion.Contracts.Notifications.Matches
DrawOfferExpiredNotification C10
DrawOfferedNotification C13
DrawRejectedNotification C10
MatchEndedNotification C29
MatchStanding C29
MatchTakenOverNotification C6
OpponentDisconnectedNotification C13
OpponentReconnectedNotification C13
ParticipationEndedNotification C38
PawnMovedNotification C28
WallPlacedNotification C32
## Bastion.Contracts.Notifications.Matchmaking
MatchFoundNotification C22
MatchFoundParticipant C22
PresenceRequestedNotification C11
SearchEndedNotification C10
SearchEndedReason E16 | Cancelled,PresenceExpired,MatchCreationFailed
## Bastion.Contracts.Notifications.Rooms
RoomClosedNotification C13
RoomClosedReason E13 | HostLeft,Kicked
RoomInvitationEndReason E16 | Declined,Expired,Withdrawn
RoomInvitationEndedNotification C16
RoomInvitationNotification C17
RoomUpdatedNotification C11
## Bastion.Contracts.PrivateChat
ConversationEntry C22
IConversationService I101 | ListConversations,MarkConversationRead,OpenConversation,SendPrivateMessage
PrivateChatMessage C20
PrivateConversationLog C26
## Bastion.Contracts.Profiles
HeadToHeadResult E16 | ViewerWon,ShownPlayerWon,Draw
IProfileService I127 | ChangePhoto,GetEditableProfile,GetPhoto,GetProfile,RemovePhoto,SaveProfile
PlayerProfileCard C44
ProfileContent C16
ProfileModeRecord C23
ProfileRejectedFault C13
ProfileRejectionReason E28 | GuestAccount,UnknownIcon,TooManyLinks,InvalidLinks,PlayerNotFound,InvalidPhoto,NoPhoto
SharedMatchEntry C22
## Bastion.Contracts.Registrations
EmailVerificationRejectedFault C10
EmailVerificationRejectionReason E13 | Invalid,Expired
EmailVerificationResendThrottledFault C10
IRegistrationService I86 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
NicknameAvailability E19 | Available,Invalid,NotAllowed,InUse
NicknameCheckResult C13
RegistrationField E25 | PreferredLanguage,BirthDate,Nickname,Email,Password,TermsLanguage
RegistrationForm C29
RegistrationRejectedFault C19
RegistrationRejectionReason E22 | InvalidData,NicknameNotAllowed,NicknameInUse,EmailInUse,OutdatedTerms
VerificationCodeDelivery E13 | Sent,NotSent
## Bastion.Contracts.Reports
IReportService I34 | ReportPlayer
PlayerReportForm C22
PlayerReportReason E22 | OffensiveLanguage,Harassment,InappropriateName,Cheating,UnsportsmanlikeConduct
ReportRejectedFault C13
ReportRejectionReason E25 | GuestAccount,InvalidTarget,InvalidReason,InvalidDescription,Duplicate,Throttled
## Bastion.Contracts.Rooms
FriendChallenge C13
IRoomInvitationService I78 | AcceptInvitation,DeclineInvitation,InviteFriend
IRoomService I144 | ChangeOptions,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
OwnRoomResult C13
RoomGameMode E16 | Classic,FourPlayers,Quick
RoomInvitationRejectedFault C13
RoomInvitationRejectionReason E31 | GuestAccount,NotFriends,FriendOffline,FriendInMatch,FriendSearchingMatch,FriendInRoom,AlreadyInvited,NoLongerValid
RoomInviteeState C19
RoomMemberState C25
RoomOptions C16
RoomRejectedFault C13
RoomRejectionReason E55 | NotificationsUnavailable,UnfinishedMatch,SearchingMatch,InRoom,InvalidOptions,RoomNotFound,RoomFull,Kicked,TooManyAttempts,TooManyPlayers,NotInRoom,NotHost,NotReadyToStart,MatchStarted,HostNotKickable,GuestAccount
RoomState C22
## Bastion.Contracts.Sessions
ISessionService I27 | KeepAlive,Subscribe
InvalidSessionFault C6
## Bastion.Domain.Accounts
Account C362 | Activate,ApplySanction,CancelTwoFactorSetup,ChangeIcon,ChangePassword,ChangePhoto,ChangePreferredLanguage,CreateGuest,DisableTwoFactor,EnableTwoFactor,GetRemainingLockMinutes,GetRemainingResendSeconds,GetTwoFactorSecret,HasPassword,+11
AccountPolicy C73 | IsSupportedLanguage,IsValidEmail,IsValidLoginIdentifier,IsValidNickname
AccountStatus E10 | Pending,Active,Suspended,Banned,Deleted
AccountType E7 | Registered,Guest
AgePolicy C21 | IsOldEnough,IsUnderAgeLimit
AuthenticatorCodePolicy C17 | IsWellFormedCode
GuestPolicy C60 | CreateNickname,GetRemainingWaitMinutes,ReadGuestNumber
LockoutPolicy C28 | GetLockDuration
NewPlayerAccount C18
NicknameSuggestionPolicy C33 | ListCandidates
PasswordPolicy C68 | FindShortfalls
PasswordShortfalls E13 | None,TooShort,TooFewCharacterGroups,ContainsNickname,ContainsEmail
TermsAcceptance R19
TermsOfUse C6
VerificationCode C117 | GetRemainingAttempts,Invalidate,IsCodeHashCorrect,IsExpiredAt,IsUsableAt,IssueForRegistration,MarkUsed,RecordFailedAttempt
VerificationCodePolicy C28 | IsValid
VerificationPurpose E7 | Registration,TwoFactor
VerificationStatus E8 | Pending,Used,Invalidated
## Bastion.Domain.Auditing
AccessAttempt R23
AccessLog C46
AccessLogResult E22 | LoginSucceeded,AccountNotFound,AccountLocked,WrongPassword,AccountPending,AccountSanctioned,TwoFactorFailed,LoginAbandoned,TwoFactorEnabled,TwoFactorDisabled,RegistrationSucceeded,RegistrationRejected,RegistrationMailFailed,AccountVerified,PasswordChanged,VoluntaryLogout,GuestCreated
## Bastion.Domain.Chat
ChatPolicy C20 | IsValidMessage
ChatWordFilter C60 | HasBannedTerm
MatchChatSubmission R18
Message C87 | CreateForMatch,CreatePrivate,GetPartnerId,IsSentBy,MarkRead
MessageChannel E7 | Match,Friends
MessageRoute R3
## Bastion.Domain.Common
Lookup C33 | Found,FromNullable,Missing
Lookup C57 | GetValue
## Bastion.Domain.Friends
FriendCodePolicy C49 | Format,IsValid,Normalize
FriendRequest C45 | GetExpirationTime,IsExpiredAt,IsSentBy
Friendship C30
FriendshipPolicy C7
## Bastion.Domain.GameModes
GameMode C16
GameModeCode E8 | Classic,FourPlayers,Quick
## Bastion.Domain.Matches
AbandonmentPreview R14
Match C973 | Abandon,AcceptDraw,BuildBoard,CanBeAbandonedBy,CanBeRated,CountActivePlayers,CountMovesBeforeNextDrawOffer,Disconnect,ExpireClock,FindDecidedFinalElo,FindDrawOfferRejection,FindWallRejection,GetNextMoveNumber,GetParticipation,+22
MatchClockPolicy C19 | IsOfferedClock
MatchClosurePolicy C27 | GetRetryDelay
MatchConnectionPolicy C10
MatchEndReason E11 | Goal,Timeout,Resignation,Draw,Abandonment,Disconnection
MatchEntrant R3
MatchFormat R22
MatchStatus E7 | InProgress,Finished
MatchType E7 | Ranked,Private
Participation C204 | GetPawnSymbol,HasEloChange,HasEnded,HasEndedByDisconnection,HasStayedAway,HasWallsLeft
ParticipationResult E8 | Won,Lost,Draw
PawnSymbol E9 | Blue,Red,Green,Yellow
## Bastion.Domain.Matches.Boards
Board R106 | CopyWithWall,GetPawnCoordinates,HasWall,IsOccupied,IsStepOpen,ListTurnOrders
BoardCoordinates R3
BoardLayout C127 | FindSquare,GetLastIndex,GetStartingCoordinates,GetStartingSquare,IsGoal,IsInside,ParseSquare,ToSquare
BoardStep R47 | Advance,GetOpposite,IsBetweenRows
PathPolicy C59 | HasPathToGoal,MeasureShortestPath
## Bastion.Domain.Matches.Draws
DrawOffer C63 | IsPending
DrawOfferOutcome E7 | Offered,Agreed
DrawOfferRejection R3
DrawOfferRejectionReason E8 | NotTwoPlayers,AlreadyOffered,TooSoon
DrawOfferStatus E9 | Pending,Accepted,Rejected,Expired
MatchDrawPolicy C6
## Bastion.Domain.Matches.HeadToHead
HeadToHeadOutcome E8 | FirstPlayerWon,SecondPlayerWon,Draw
HeadToHeadPolicy C47 | Decide
HeadToHeadScore R32 | Tally
HeadToHeadStanding R14
## Bastion.Domain.Matches.Moves
Move C78 | GetDestination,GetWall
MoveTiming R5
MoveType E7 | PawnMove,Wall
PawnMove R22
PawnMovePolicy C68 | ListReachableSquares
## Bastion.Domain.Matches.Walls
Wall R19
WallOrientation E7 | Horizontal,Vertical
WallPlacement R21
WallPolicy C76 | FindRejection,IsGrooveOnBoard
WallRejection R3
WallRejectionReason E9 | NoWallsLeft,OutOfBoard,GrooveTaken,WouldBlockPlayer
## Bastion.Domain.Matchmaking
MatchSearch C100 | CanFace,ConfirmPresence,HasPresenceExpired,IsSearching,ShouldStartPresenceCheck,StartPresenceCheck
MatchmakingPolicy C34 | GetEloWindow,GetPlayersPerMatch
SearchChoice R23 | IsValid
SearchStatus E7 | Searching,AwaitingPresence
## Bastion.Domain.Moderation
BannedWord C15
BannedWordScope E8 | Nickname,Chat,Both
ModerationAction E7 | SanctionApplied,SuspensionLifted
ModerationLogEntry C32
Report C56 | Attend
ReportPolicy C58 | GetRemainingWaitMinutes,HasReachedLimit,IsStrikeReached,IsValidDescription
ReportReason E10 | OffensiveLanguage,Harassment,InappropriateName,Cheating,UnsportsmanlikeConduct
ReportStatus E7 | Pending,Attended
ReportSubmission R21 | HasEvidence
Sanction C77 | ForStrike,IsInEffectAt,IsPermanent
SanctionScope E7 | Account,Chat
StrikePolicy C41 | GetDuration,GetScope,GetStrikeNumber,IsPermanent
## Bastion.Domain.Profiles
LinkDefect E9 | NotWebAddress,TooLong,UnlistedNetwork,NotProfileLink
ProfileAvatar R20
ProfilePhotoPolicy C84 | CreateFileName,IsValidFileName,IsValidPhoto,ToPhotoId
ProfilePolicy C59 | FindLinkDefect,IsPredefinedIcon
SocialLink C32
SocialNetwork E12 | Facebook,Instagram,Kick,TikTok,Twitch,X,YouTube
SocialNetworkCatalog C162 | FindNetwork,ReadProfileAddress,ReadProfileLink
SocialProfileLink R24
## Bastion.Domain.Rooms
FailedCodeAttemptHistory C53 | GetRetryDelay,HasAttempts,IsLimitReached,Record
Room C109 | ChangeSettings,Close,FinishMatch,Open,StartMatch
RoomIdentity R18
RoomInvitation C29 | GetRemainingTime,IsExpiredAt
RoomMember C35
RoomOpening R21
RoomPolicy C47 | IsValidClock,IsValidCode,IsValidWallCount,NormalizeCode
RoomSettings R29 | IsValid
RoomStatus E8 | Open,InMatch,Closed
WaitingRoom C259 | Admit,AdmitInvitee,CanSeatAllMembers,ChangeSettings,FindInvitation,FindMember,HasInvited,HasKicked,Invite,IsFull,IsHost,IsHostNamed,IsReadyToStart,Kick,+5
## Bastion.Domain.Sessions
ClientConnection R27
Session C69 | Close,IsActiveAt
SessionCloseReason E8 | VoluntaryLogout,CredentialsChanged,Sanction
## Bastion.Domain.Statistics
EloDuel R16
EloPolicy C66 | CalculateFinalElo
ModeStatistic C64 | RecordAbandonment,RecordMatch,StartFor
RankingPolicy C20 | CountMissingMatches,IsQualified
## Bastion.Domain.Text
TextPattern C19 | Create
## Bastion.Logging
SafeExceptionRenderer C211 | RenderObject
## Bastion.Server.Adapters
AdaptersRegistration C127 | AddBastionAdapters,AddBastionMail,AddBastionProfilePhotos,AddBastionVerificationCodes
## Bastion.Server.Adapters.Friends
FriendCodeGenerator C13 | CreateCode
## Bastion.Server.Adapters.Mail
FolderVerificationEmailSender C60 | Send
MailDeliveryMode E7 | Smtp,Folder
MailSettings C64 | Validate
SmtpVerificationEmailSender C125 | Send
VerificationEmailComposer C67 | Compose
## Bastion.Server.Adapters.Matchmaking
TurnOrderShuffler C17 | ShuffleTurnOrder
## Bastion.Server.Adapters.Persistence
ActivePlayerQuery C18 | FilterActivePlayers
BastionDbContext C76 | RunDeleteProcedure
DatabaseFailureTranslator C36 | Run
DeletedRowCount C6
NewContextRunner C36 | Run
UnitOfWork C175 | RunInTransaction,SaveChanges
## Bastion.Server.Adapters.Persistence.Configurations
AccessLogConfiguration C24 | Configure
AccountConfiguration C51 | Configure
BannedWordConfiguration C23 | Configure
DrawOfferConfiguration C20 | Configure
EnumColumnMapping C39 | HasUpperSnakeCaseConversion
FriendRequestConfiguration C31 | Configure
FriendshipConfiguration C22 | Configure
GameModeConfiguration C21 | Configure
MatchConfiguration C39 | Configure
MessageConfiguration C25 | Configure
ModeStatisticConfiguration C17 | Configure
ModerationLogEntryConfiguration C24 | Configure
MoveConfiguration C30 | Configure
ParticipationConfiguration C26 | Configure
ReportConfiguration C24 | Configure
RoomConfiguration C26 | Configure
SanctionConfiguration C25 | Configure
SessionConfiguration C31 | Configure
SocialLinkConfiguration C18 | Configure
VerificationCodeConfiguration C28 | Configure
## Bastion.Server.Adapters.Persistence.Conversions
UpperSnakeCaseEnumConverter C43
## Bastion.Server.Adapters.Persistence.Repositories
AccessLogRepository C38 | Add,ListGuestEntryTimesAfter
AccountRepository C164 | Add,FindById,FindByLoginIdentifier,FindByNickname,FindPlayerIdentity,FindPlayerIdentityByFriendCode,IsEmailTaken,IsFriendCodeTaken,IsNicknameTaken,ListPlayerIdentities,LockForUpdate,SearchPlayerIdentities,TakeNextGuestNumber
BannedWordRepository C36 | ListChatTerms,ListNicknameTerms
FriendRequestRepository C123 | Add,FindBetween,ListInvolving,ListReceived,ListSent,Remove
FriendshipRepository C76 | Add,ListFriendAccountIds,ListFriends,Remove
GameModeRepository C46 | ListActiveGameModeIds,ListActiveGameModes,ListGameModes
MatchRepository C447 | FindAccountIdsWithUnfinishedParticipation,FindActiveGameMode,FindEloRating,FindEloRatingsByAccountId,FindGameMode,FindMatch,FindMatchIdsWithAbsentPlayer,FindMatchIdsWithRunOutClock,FindMatchesInProgress,FindModeStatistics,FindNicknames,FindUnfinishedMatchId,HasUnfinishedParticipation,SaveClosureWithoutMove,+8
MessageRepository C93 | Add,CountUnreadByAuthor,ListConversation,ListLatestPerPartner,MarkRead
ModeStatisticRepository C103 | Add,CountQualified,CountQualifiedAhead,ListByAccount,ListQualifiedPage
ModerationLogRepository C24 | Add
PlayedMatchRepository C203 | CountFinished,ListFinishedPage,ListSharedFinished
ReportRepository C73 | Add,HasDuplicate,IsMatchParticipant,ListPending,ListSubmissionTimes
RoomRepository C144 | AddRoom,ChangeRoomSettings,CloseOpenRooms,CloseRoom,IsCodeTaken,IsRoomInMatch,SaveRoomMatch
SanctionRepository C50 | Add,CountReceived,ListAccountSanctions,ListChatSanctions
SessionRepository C43 | Add,FindByTokenHash,ListOpen
SocialLinkRepository C51 | Add,ListUrlsByAccount,RemoveAll
VerificationCodeRepository C49 | Add,FindPending,ListPending
## Bastion.Server.Adapters.Profiles
ProfilePhotoFolder C105 | Delete,Read,Write
ProfilePhotoSettings C18
## Bastion.Server.Adapters.Rooms
RoomCodeGenerator C13 | CreateCode
## Bastion.Server.Adapters.Security
AesGcmSecretProtector C56 | Protect,Unprotect
Base32Encoder C42 | Encode
ISecretProtector I8 | Protect,Unprotect
PasswordHasher C62 | HashNewPassword,IsPasswordCorrect,SimulatePasswordCheck
SessionTokenGenerator C29 | Generate,Hash
TotpTwoFactorProvider C123 | CreateKey,FindMatchingTimeStep
VerificationCodeGenerator C42 | Generate,Hash
## Bastion.Server.Application.Accounts
AccountRestrictedException C38 | ForLockStarted,ForLockedAccount
AccountRestriction E10 | Locked,Pending,Suspended,Banned,TooManyAttempts
AccountUniqueField E8 | Nickname,Email,FriendCode
DuplicateAccountFieldException C14
IAccountRepository I34 | Add,FindById,FindByLoginIdentifier,FindByNickname,FindPlayerIdentity,FindPlayerIdentityByFriendCode,IsEmailTaken,IsFriendCodeTaken,IsNicknameTaken,ListPlayerIdentities,LockForUpdate,SearchPlayerIdentities,TakeNextGuestNumber
IVerificationCodeRepository I14 | Add,FindPending,ListPending
LoggedInPlayer C25
PlayerIdentity R39 | FromAccount
SessionAttempt R23
## Bastion.Server.Application.Accounts.Guests
GuestEntryRejectedException C14
GuestEntryService C120 | EnterAsGuest
IGuestEntryService I37 | EnterAsGuest
## Bastion.Server.Application.Accounts.Languages
IPreferredLanguageService I24 | ChangePreferredLanguage
PreferredLanguageService C45 | ChangePreferredLanguage
UnsupportedLanguageException C14
## Bastion.Server.Application.Accounts.Login
ILoginService I66 | AbandonLogIn,CompleteLogIn,LogIn
InvalidCredentialsException C23
LoginService C232 | AbandonLogIn,CompleteLogIn,LogIn
TwoFactorRequiredException C17
## Bastion.Server.Application.Accounts.Passwords
IPasswordChangeService I33 | ChangePassword
PasswordChange R19
PasswordChangeRejectedException C14
PasswordChangeRejection E9 | WrongPassword,SamePassword,PolicyNotMet,GuestAccount
PasswordChangeService C200 | ChangePassword
## Bastion.Server.Application.Accounts.TwoFactor
AuthenticatorCodeRejectedException C21
AuthenticatorCodeRejection E8 | WrongCode,AttemptsExhausted,CodeAlreadyUsed
AuthenticatorSetup R23
ITwoFactorSettingsService I125 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteEnablingTwoFactor,IsTwoFactorEnabled,StartDisablingTwoFactor,StartEnablingTwoFactor
ITwoFactorVerifier I17 | FindPending,Start,StartSetup,Verify
InvalidVerificationException C23
PendingVerification R18
TwoFactorRejectedException C14
TwoFactorRejection E8 | WrongPassword,AlreadyEnabled,AlreadyDisabled
TwoFactorSettingsService C224 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteEnablingTwoFactor,IsTwoFactorEnabled,StartDisablingTwoFactor,StartEnablingTwoFactor
TwoFactorVerifier C168 | FindPending,Start,StartSetup,Verify
VerificationAnswer R19
## Bastion.Server.Application.Auditing
IAccessLogRepository I12 | Add,ListGuestEntryTimesAfter
## Bastion.Server.Application.Chat
ChatLine R23
ChatMessageRejectedException C24
ChatModerator C52 | FindMuteStatus,ScreenMessage
ChatMuteStatus R29 | FromSanctionsInEffect
ChatRateLimiter C41 | TryAllowMessage
ChatRejection E11 | InvalidMessage,Muted,BannedTerm,TooFast,NotFriends,PlayerNotFound
IChatModerator I10 | FindMuteStatus,ScreenMessage
IChatRateLimiter I8 | TryAllowMessage
PostedChatLine R18
## Bastion.Server.Application.Chat.LobbyChat
ChatHistoryEntry R18
IChatBroadcaster I8 | Broadcast,CountListeners
ILobbyChatRoom I12 | CountListeners,ListRecent,Post
ILobbyChatService I43 | OpenLobbyChat,SendMessage
LobbyChatHistory R26
LobbyChatRoom C59 | CountListeners,ListRecent,Post
LobbyChatService C64 | OpenLobbyChat,SendMessage
## Bastion.Server.Application.Chat.MatchChat
ChatChannelForbiddenException C23
IMatchChatNotifier I8 | NotifyMatchChatMessage
IMatchChatService I33 | SendMessage
MatchChatService C76 | SendMessage
## Bastion.Server.Application.Common
ConcurrentChangeException C23
IUnitOfWork I50 | RunInTransaction,SaveChanges
## Bastion.Server.Application.Friends
FriendshipRejectedException C14
FriendshipRejection E13 | PlayerNotFound,OwnAccount,AlreadyFriends,RequestAlreadySent,FriendLimitReached,RecipientFriendLimitReached,RequestNotFound,NotFriends
IFriendNotifier I15 | NotifyFriendshipRequested,NotifyFriendshipStarted,NotifyPresenceChanged
IFriendRequestRepository I21 | Add,FindBetween,ListInvolving,ListReceived,ListSent,Remove
IFriendshipRepository I16 | Add,ListFriendAccountIds,ListFriends,Remove
## Bastion.Server.Application.Friends.Presence
FriendPresence E7 | Connected,Disconnected
FriendPresenceChange R22
FriendPresenceService C67 | ReportConnected,ReportDisconnected
IFriendPresenceService I23 | ReportConnected,ReportDisconnected
## Bastion.Server.Application.Friends.Requests
FriendRequestBoard R26
FriendRequestOutcome E7 | RequestSent,FriendshipStarted
FriendRequestService C245 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,RejectFriendRequest,SearchPlayers,SendFriendRequest
FriendRequestSummary R22
IFriendRequestService I106 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,RejectFriendRequest,SearchPlayers,SendFriendRequest
## Bastion.Server.Application.Friends.Roster
FriendListService C69 | ListFriends,RemoveFriend
FriendRoster R23
FriendStatus R19
FriendSummary R19
IFriendListService I36 | ListFriends,RemoveFriend
IPlayerPresence I6 | IsPlayerConnected
## Bastion.Server.Application.Friends.Search
FriendCodeUnavailableException C23
FriendRelationship E10 | None,RequestSent,RequestReceived,AlreadyFriends,OwnAccount
FriendRelationshipResolver C69 | Load,Resolve
IFriendCodeGenerator I6 | CreateCode
PlayerDirectory C67 | DrawFreeFriendCode,FindByCodeOrNickname,FindByFriendCode
PlayerSearchResult R19
## Bastion.Server.Application.GameModes
IGameModeRepository I13 | ListActiveGameModeIds,ListActiveGameModes,ListGameModes
## Bastion.Server.Application.Matches
IMatchGate I12 | HasPendingClosure,Run
IMatchRepository I57 | FindAccountIdsWithUnfinishedParticipation,FindActiveGameMode,FindEloRating,FindEloRatingsByAccountId,FindGameMode,FindMatch,FindMatchIdsWithAbsentPlayer,FindMatchIdsWithRunOutClock,FindMatchesInProgress,FindModeStatistics,FindNicknames,FindUnfinishedMatchId,HasUnfinishedParticipation,SaveClosureWithoutMove,+8
MatchBoardSize C24 | Find
MatchGate C69 | HasPendingClosure,Run
MatchNotJoinedException C23
MatchRepositoryException C29
## Bastion.Server.Application.Matches.Abandonment
IMatchAbandonmentService I61 | AbandonForSanction,AbandonMatch,PreviewAbandonment
MatchAbandonmentService C135 | AbandonForSanction,AbandonMatch,PreviewAbandonment
## Bastion.Server.Application.Matches.Clock
IMatchClockService I29 | ExpireRunOutClocks,ResolveAbsences
MatchClockService C109 | ExpireRunOutClocks,ResolveAbsences
## Bastion.Server.Application.Matches.Closure
IMatchCloser I25 | AnnounceDeparture,AnnounceEnd,CloseAfterMove,CloseWithoutMove,CompleteClosure,DescribeDeparture,DescribeEnd,ExpireClock,ResolveAbsence
IMatchClosureRetryService I17 | RetryDueClosures
IMatchClosureStore I16 | Find,Keep,ListDue,Remove
IMatchEndNotifier I13 | NotifyMatchEnded,NotifyParticipationEnded
MatchCloser C352 | AnnounceDeparture,AnnounceEnd,CloseAfterMove,CloseWithoutMove,CompleteClosure,DescribeDeparture,DescribeEnd,ExpireClock,ResolveAbsence
MatchClosure R29
MatchClosureKind E7 | AfterMove,WithoutMove
MatchClosurePendingException C25
MatchClosureRetryService C74 | RetryDueClosures
MatchClosureStore C51 | Find,Keep,ListDue,Remove
MatchEndNotice R19
MatchEnding R12
ParticipationEndNotice R25
PendingMatchClosure R14
PlayerStanding R20
## Bastion.Server.Application.Matches.Connection
IMatchConnectionNotifier I13 | NotifyOpponentDisconnected,NotifyOpponentReconnected
IMatchConnectionService I58 | FindOngoingMatch,MarkDisconnected,RecoverMatchesAfterRestart,RejoinMatch
MatchConnectionService C225 | FindOngoingMatch,MarkDisconnected,RecoverMatchesAfterRestart,RejoinMatch
MatchSnapshot R23
OpponentDisconnection R5
## Bastion.Server.Application.Matches.Draws
DrawAnswer R3
DrawNotPendingException C23
DrawOfferRejectedException C20
IMatchDrawNotifier I12 | NotifyDrawExpired,NotifyDrawOffered,NotifyDrawRejected
IMatchDrawService I49 | OfferDraw,RespondToDraw
MatchDrawService C137 | OfferDraw,RespondToDraw
## Bastion.Server.Application.Matches.Moves
ChosenPawnMove R21
ChosenWall R14
IMatchMoveNotifier I10 | NotifyPawnMoved,NotifyWallPlaced
IMatchMoveService I64 | MovePawn,PlaceWall
IllegalMoveException C23
IllegalWallException C18
MatchMoveService C289 | MovePawn,PlaceWall
NotYourTurnException C19
PawnMoveNotice R16
WallPlacementNotice R20
## Bastion.Server.Application.Matchmaking
IMatchmakingNotifier I15 | HasNotificationChannel,NotifyMatchFound,NotifyPresenceRequested,NotifySearchEnded
MatchPairing R21
SearchEndReason E8 | Cancelled,PresenceExpired,MatchCreationFailed
## Bastion.Server.Application.Matchmaking.Creation
CreatedMatch R24
CreatedMatchParticipant R22
IRankedMatchCreator I8 | CreateMatch
ITurnOrderShuffler I8 | ShuffleTurnOrder
RankedMatchCreator C135 | CreateMatch
## Bastion.Server.Application.Matchmaking.Pool
IMatchmakingDispatcher I8 | ReviewAndNotify
IMatchmakingPool I22 | ConfirmPresence,FindSearchStart,IsAwaitingPresence,IsSearching,Review,TryAdd,TryRemove
MatchmakingDispatcher C45 | ReviewAndNotify
MatchmakingPool C194 | ConfirmPresence,FindSearchStart,IsAwaitingPresence,IsSearching,Review,TryAdd,TryRemove
PoolReview R28
PresenceRequest R5
## Bastion.Server.Application.Matchmaking.Search
IMatchSearchService I44 | CancelSearch,ConfirmPresence,StartSearch
IMatchmakingPlayerVerifier I10 | VerifyPlayerCanSearch
MatchSearchService C78 | CancelSearch,ConfirmPresence,StartSearch
MatchmakingPlayerVerifier C61 | VerifyPlayerCanSearch
SearchRejectedException C14
SearchRejection E9 | NotificationsUnavailable,UnfinishedMatch,InRoom,InvalidChoice
## Bastion.Server.Application.Moderation
IBannedWordRepository I10 | ListChatTerms,ListNicknameTerms
IModerationLogRepository I8 | Add
IPlayerReportService I20 | ReportPlayer
IReportRepository I18 | Add,HasDuplicate,IsMatchParticipant,ListPending,ListSubmissionTimes
ISanctionNotifier I8 | NotifySanctionApplied
ISanctionRepository I15 | Add,CountReceived,ListAccountSanctions,ListChatSanctions
PlayerReport R16
PlayerReportService C232 | ReportPlayer
ReportRejectedException C19
ReportRejection E10 | InvalidTarget,InvalidReason,InvalidDescription,Duplicate,Throttled
## Bastion.Server.Application.PlayedMatches
IPlayedMatchRepository I12 | CountFinished,ListFinishedPage,ListSharedFinished
IPlayedMatchService I25 | ListPlayedMatches
PlayedMatch R32 | FindOwnEndReason
PlayedMatchEntry R19
PlayedMatchFilter R27
PlayedMatchPage R22
PlayedMatchSelection R29
PlayedMatchService C73 | ListPlayedMatches
SharedMatch R25
SharedStandings R20
## Bastion.Server.Application.PrivateChat
ConversationPartner R19
ConversationSummary R22
IMessageRepository I18 | Add,CountUnreadByAuthor,ListConversation,ListLatestPerPartner,MarkRead
IPrivateChatService I76 | ListConversations,MarkConversationRead,OpenConversation,SendPrivateMessage
IPrivateMessageNotifier I6 | NotifyPrivateMessage
PrivateChatService C178 | ListConversations,MarkConversationRead,OpenConversation,SendPrivateMessage
PrivateConversation R28
PrivateMessageDelivery R21
PrivateMessageDraft R19
PrivateMessageEntry R19
## Bastion.Server.Application.Profiles
EditableProfile R21
IProfileEditService I43 | GetEditableProfile,SaveProfile
IProfilePhotoFolder I12 | Delete,Read,Write
IProfilePhotoService I61 | ChangePhoto,GetPhoto,RemovePhoto
IProfileQueryService I31 | GetProfile
ISocialLinkRepository I13 | Add,ListUrlsByAccount,RemoveAll
ModeRecord R20
PlayerProfile R25
ProfileEditService C131 | GetEditableProfile,SaveProfile
ProfileOwner R25
ProfilePhotoFolderException C23
ProfilePhotoService C164 | ChangePhoto,GetPhoto,RemovePhoto
ProfileQueryService C140 | GetProfile
ProfileRejectedException C20
ProfileRejection E12 | GuestAccount,UnknownIcon,TooManyLinks,InvalidLinks,PlayerNotFound,InvalidPhoto,NoPhoto
ProfileShowcase R20
SharedMatchSummary R29
SharedRecord R23
## Bastion.Server.Application.Ranking
EloSummary R3
IModeStatisticRepository I17 | Add,CountQualified,CountQualifiedAhead,ListByAccount,ListQualifiedPage
IRankingService I56 | ListRankingPage,SearchRanking
RankingEntry R25
RankingFilter R33 | CreateForFriends,CreateGlobal
RankingPage R24
RankingPaging R28 | Create
RankingRejectedException C14
RankingRejection E7 | MissingQuery,GameModeUnavailable
RankingScope E7 | Global,Friends
RankingSearchTerm R19
RankingSelection R5
RankingService C196 | ListRankingPage,SearchRanking
## Bastion.Server.Application.Registrations
AccountRegistrationService C516 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
IAccountRegistrationService I73 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
IVerificationEmailSender I6 | Send
NicknameAvailability E9 | Available,Invalid,NotAllowed,InUse
NicknameCheck R19
RegistrationField E11 | PreferredLanguage,BirthDate,Nickname,Email,Password,TermsLanguage
RegistrationForm C20
RegistrationProblem E10 | InvalidData,NicknameNotAllowed,NicknameInUse,EmailInUse,OutdatedTerms
RegistrationRejectedException C16
RegistrationRejection R26
VerificationCodeDelivery E7 | Sent,NotSent
VerificationEmail C12
VerificationEmailException C23
VerificationRejectedException C14
VerificationRejection E7 | Invalid,Expired
VerificationResendThrottledException C14
## Bastion.Server.Application.Rooms
IPrivateMatchCreator I9 | CreateMatch
IPrivateRoomService I125 | ChangeSettings,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
IRoomCodeGenerator I6 | CreateCode
IRoomKeeper I37 | ChangeSettings,CloseRoomsLeftOpen,DeclineInvitation,EndInvitationsTo,ExpireInvitations,FindRoomOf,Invite,Join,JoinInvited,Kick,Leave,Open,SetReady,StartMatch
IRoomNotifier I16 | NotifyInvitationEnded,NotifyInvited,NotifyKicked,NotifyRoomClosed,NotifyRoomUpdated
IRoomPlayerVerifier I13 | VerifyPlayerCanBeInvited,VerifyPlayerCanEnterRoom,VerifyRegisteredPlayerCanEnterRoom
IRoomRegistry I42 | Admit,AdmitInvitee,ChangeSettings,CreateUnusedCode,DeclineInvitation,FindHostedRoom,FindRoomOf,Invite,IsInRoom,Kick,Leave,RemoveExpiredInvitations,RemoveInvitationsTo,SetReady,+2
IRoomRepository I22 | AddRoom,ChangeRoomSettings,CloseOpenRooms,CloseRoom,IsCodeTaken,IsRoomInMatch,SaveRoomMatch
IRoomSettingsValidator I8 | Validate
OpenRoomNotFoundException C23
PrivateMatchCreator C77 | CreateMatch
PrivateRoomService C110 | ChangeSettings,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
RequestedRoomSettings R5
RoomCodeUnavailableException C23
RoomDeparture R22
RoomKeeper C264 | ChangeSettings,CloseRoomsLeftOpen,DeclineInvitation,EndInvitationsTo,ExpireInvitations,FindRoomOf,Invite,Join,JoinInvited,Kick,Leave,Open,SetReady,StartMatch
RoomKick R10
RoomMemberSnapshot R18
RoomPlayerVerifier C101 | VerifyPlayerCanBeInvited,VerifyPlayerCanEnterRoom,VerifyRegisteredPlayerCanEnterRoom
RoomRegistry C434 | Admit,AdmitInvitee,ChangeSettings,CreateUnusedCode,DeclineInvitation,FindHostedRoom,FindRoomOf,Invite,IsInRoom,Kick,Leave,RemoveExpiredInvitations,RemoveInvitationsTo,SetReady,+2
RoomRejectedException C33
RoomRejection E20 | NotificationsUnavailable,UnfinishedMatch,SearchingMatch,InRoom,InvalidSettings,RoomNotFound,RoomFull,Kicked,TooManyAttempts,TooManyPlayers,NotInRoom,NotHost,NotReadyToStart,MatchStarted,HostNotKickable
RoomRepositoryException C29
RoomSettingsValidator C39 | Validate
RoomSnapshot R87 | CanSeatAllMembers,Capture,GetHost,GetInvitation,GetSeatCount,ListAccountIdsExcept
## Bastion.Server.Application.Rooms.Invitations
EndedInvitation R22
FriendInvitationService C104 | AcceptInvitation,DeclineInvitation,InviteFriend
IFriendInvitationService I67 | AcceptInvitation,DeclineInvitation,InviteFriend
InvitationSnapshot R29 | Capture
RequestedInvitation R19
RoomInvitationEndReason E8 | Declined,Expired,Withdrawn
RoomInvitationRejectedException C22
RoomInvitationRejection E12 | NotFriends,FriendOffline,FriendInMatch,FriendSearchingMatch,FriendInRoom,AlreadyInvited,NoLongerValid
## Bastion.Server.Application.Security
AuthenticatorKey R23
GeneratedToken C19
HashedPassword C19
IPasswordHasher I10 | HashNewPassword,IsPasswordCorrect,SimulatePasswordCheck
ISessionTokenGenerator I8 | Generate,Hash
ITwoFactorProvider I12 | CreateKey,FindMatchingTimeStep
IVerificationCodeGenerator I8 | Generate,Hash
## Bastion.Server.Application.Sessions
ConnectedPlayer R21
GuestAccountException C23
ILogoutService I21 | LogOut
ISessionRepository I14 | Add,FindByTokenHash,ListOpen
ISessionVerifier I15 | Verify,VerifyIdentity,VerifyRegistered,VerifyRegisteredIdentity
InvalidSessionException C23
LogoutService C57 | LogOut
SessionVerifier C100 | Verify,VerifyIdentity,VerifyRegistered,VerifyRegisteredIdentity
## Bastion.Server.Host
Program C137 | Main
SecuritySettings C22
ServerCertificate C54 | ApplyTo,Dispose,Load
ServerSettings C12
ServiceBindings C48 | CreateLargeMessageBinding,CreateNotificationBinding,CreateStandardBinding
ServiceRegistration C226 | AddBastionApplication,AddBastionHost,AddBastionServices
ValidatedSettings C43 | Load
## Bastion.Server.Host.Accounts
AccountService C157 | AbandonLogIn,CompleteLogIn,EnterAsGuest,LogIn
AccountSettingsService C102 | ChangePassword,ChangePreferredLanguage,LogOut
AccountSettingsTranslator C81 | RequireChange,RequireLanguageCode,ToFault
LoginTranslator C130 | ToAttempt,ToConnection,ToFault,ToSession
TwoFactorService C192 | AbandonDisablingTwoFactor,AbandonEnablingTwoFactor,CompleteDisablingTwoFactor,CompleteEnablingTwoFactor,IsTwoFactorEnabled,StartDisablingTwoFactor,StartEnablingTwoFactor
TwoFactorTranslator C144 | RequireAnswer,ToFault,ToIssuedVerification,ToSetup
## Bastion.Server.Host.Chat
ChatService C93 | OpenLobbyChat,SendChatMessage,SendMatchChatMessage
ChatTranslator C133 | RequireText,ToChatLog,ToFault,ToLobbyChatNotification,ToMatchChatNotification,ToReceipt
## Bastion.Server.Host.Common
CallerAddress C31 | GetCurrent
ContractArray C21 | ConvertAll
FaultExceptionFactory C17 | Create
ServiceFailureHandler C91 | AddBindingParameters,ApplyDispatchBehavior,HandleError,ProvideFault,Validate
## Bastion.Server.Host.Friends
FriendPresenceReporter C63 | ReportDisconnected
FriendshipService C160 | AcceptFriendRequest,CancelFriendRequest,ListFriendRequests,ListFriends,RejectFriendRequest,RemoveFriend,SearchPlayers,SendFriendRequest
FriendshipTranslator C198 | ToFault,ToFriendList,ToFriendRequestList,ToFriendRequestResult,ToFriendshipStartedNotification,ToPresenceNotification,ToRelationship,ToRequestNotification,ToSearchEntries
IFriendPresenceReporter I6 | ReportDisconnected
## Bastion.Server.Host.Leaderboards
LeaderboardService C103 | ListLeaderboardPage,SearchLeaderboardPlayers
LeaderboardTranslator C159 | ToFault,ToLeaderboardEntries,ToLeaderboardGameMode,ToLeaderboardPage,ToRankingSearchTerm,ToRankingSelection
## Bastion.Server.Host.MatchHistory
MatchHistoryService C57 | ListMatchHistory
MatchHistoryTranslator C144 | RequireSelection,ToFault,ToMatchHistoryPage
## Bastion.Server.Host.Matches
MatchClockBackgroundService C61
MatchClosureRetryBackgroundService C45
MatchConnectionWatcher C85 | StartAsync,StopAsync
MatchService C211 | AbandonMatch,FindOngoingMatch,MovePawn,OfferDraw,PlaceWall,PreviewAbandonment,RejoinMatch,RespondToDraw
MatchSnapshotTranslator C183 | ToContractSnapshot,ToOngoingMatch
MatchTranslator C308 | CreateUnreadableWallFault,ToChosenPawnMove,ToChosenWall,ToContractEndReason,ToContractOrientation,ToContractPreview,ToContractResult,ToFault,ToMatchEndedNotification,ToParticipationEndedNotification,ToPawnMovedNotification,ToWallPlacedNotification
## Bastion.Server.Host.Matchmaking
MatchmakingBackgroundService C36
MatchmakingService C109 | CancelSearch,ConfirmPresence,StartSearch
MatchmakingTranslator C132 | ToFault,ToMatchFoundNotification,ToPresenceRequestedNotification,ToSearchChoice,ToSearchEndedNotification
## Bastion.Server.Host.PrivateChat
ConversationService C120 | ListConversations,MarkConversationRead,OpenConversation,SendPrivateMessage
PrivateChatTranslator C87 | ToConversationEntries,ToConversationLog,ToPrivateMessageNotification,ToReceipt
## Bastion.Server.Host.Profiles
ProfileService C153 | ChangePhoto,GetEditableProfile,GetPhoto,GetProfile,RemovePhoto,SaveProfile
ProfileTranslator C186 | RequireNickname,RequirePhoto,RequireProfile,ToFault,ToProfileCard,ToProfileContent
## Bastion.Server.Host.Registrations
RegistrationService C163 | CheckNickname,Register,ResendVerificationCode,VerifyEmail
RegistrationTranslator C238 | ToAttempt,ToCheckResult,ToContractDelivery,ToFault,ToForm
## Bastion.Server.Host.Reports
ReportService C169 | ReportPlayer
ReportTranslator C100 | RequireReport,ToFault,ToSanctionAppliedNotification
## Bastion.Server.Host.Rooms
RoomCleanupService C79 | StartAsync,StopAsync
RoomInvitationExpiryService C37
RoomInvitationService C125 | AcceptInvitation,DeclineInvitation,InviteFriend
RoomService C180 | ChangeOptions,CreateRoom,FindOwnRoom,JoinRoom,KickPlayer,LeaveRoom,SetReady,StartMatch
RoomTranslator C317 | ToClosedNotification,ToFault,ToInvitationRejectedFault,ToOwnRoomResult,ToRequestedSettings,ToRoomInvitationEndedNotification,ToRoomInvitationNotification,ToRoomRejectedFault,ToState,ToUpdatedNotification
## Bastion.Server.Host.Sessions
INotificationChannelRegistry I12 | RegisterChannel
NotificationChannelRegistry C479 | Broadcast,CountListeners,HasNotificationChannel,IsPlayerConnected,NotifyDrawExpired,NotifyDrawOffered,NotifyDrawRejected,NotifyFriendshipRequested,NotifyFriendshipStarted,NotifyInvitationEnded,NotifyInvited,NotifyKicked,NotifyMatchChatMessage,NotifyMatchEnded,+14
NotificationSubscription C133 | Enqueue
PlayerDisconnectedEventArgs C13
SessionService C85 | KeepAlive,Subscribe
SessionTranslator C40 | RequireSessionToken,ToFault,ToSessionAttempt
# base de datos
scripts: 01_create_database.sql,02_create_tables.sql,03_insert_test_data.sql,04_insert_leaderboard_demo.sql,05_create_friends.sql,06_insert_chat_test_data.sql,07_create_private_messages.sql,08_add_turn_clock.sql,09_add_two_factor_key.sql,10_allow_repeated_registration_codes.sql,11_remove_pending_close.sql,12_add_profile_icon_and_links.sql,13_add_profile_photo.sql,14_add_guest_numbers.sql,15_report_players.sql,16_remove_out_of_scope.sql,17_track_ended_sanctions.sql,18_remove_unused_close_reasons.sql,19_add_disconnection_end.sql,20_friend_request_delete_rows_affected.sql,21_remove_unused_log_values.sql
## tablas
AccessLog | 02_create_tables.sql | AccessLogId,AccountId,EnteredIdentifier,Result,IpAddress,OccurredAt
Account | 02_create_tables.sql | AccountId,AccountType,AccountStatus,Role,Nickname,Email,PasswordHash,PasswordSalt,BirthDate,PreferredLanguage,FailedAttempts,LastFailedAttemptAt,LockedUntil,IsTwoFactorEnabled,RegisteredAt,LastVerificationSentAt,LastRecoverySentAt,TermsVersion,TermsLanguage,TermsAcceptedAt,DeletedAt
Appeal | 02_create_tables.sql | AppealId,SanctionId,Text,HasFlaggedLanguage,SubmittedAt,Status,ModeratorId,AssignedAt,ResolutionNote,ResolvedAt
BannedWord | 02_create_tables.sql | BannedWordId,Term,Language,Scope
Block | 02_create_tables.sql | BlockerId,BlockedId,BlockedAt
DrawOffer | 02_create_tables.sql | DrawOfferId,MatchId,OffererId,MoveNumber,OfferedAt,Status,RespondedAt
FriendRequest | 05_create_friends.sql | RequesterId,RecipientId,RequestedAt,PairLowId,PairHighId
Friendship | 05_create_friends.sql | AccountAId,AccountBId,BefriendedAt
GameMode | 02_create_tables.sql | GameModeId,Code,BoardSize,PlayerCount,WallsPerPlayer,IsActive
Match | 02_create_tables.sql | MatchId,GameModeId,MatchType,Status,ClockMinutes,StartedAt,EndedAt,EndReason,CurrentTurn
Message | 02_create_tables.sql | MessageId,AuthorId,Channel,MatchId,RoomId,Text,SentAt
ModeStatistic | 02_create_tables.sql | AccountId,GameModeId,EloRating,LastMatchAt,MatchesPlayed,MatchesWon,MatchesLost,Abandonments
ModerationLog | 02_create_tables.sql | ModerationLogId,ModeratorId,Action,AffectedAccountId,Detail,OccurredAt
Move | 02_create_tables.sql | MatchId,MoveNumber,AccountId,MoveType,FromSquare,ToSquare,Groove,Orientation,TimeSpent,PlayedAt
Mute | 02_create_tables.sql | AccountId,MutedId,MutedAt
Participation | 02_create_tables.sql | MatchId,AccountId,TurnOrder,PawnSymbol,CurrentSquare,RemainingWalls,RemainingClock,InitialElo,FinalElo,EloChange,Result,Placement,EndReason,IsConnected,DisconnectedAt,IsFinished
Report | 02_create_tables.sql | ReportId,ReporterId,ReportedId,Reason,Description,MatchId,SubmittedAt,Status,ModeratorId,AssignedAt,ResolutionNote,ResolvedAt
Room | 02_create_tables.sql | RoomId,Code,HostId,GameModeId,WallsPerPlayer,ClockMinutes,Status,MatchId,CreatedAt,LastActivityAt
Sanction | 02_create_tables.sql | SanctionId,AccountId,ModeratorId,ReportId,Scope,SanctionType,Reason,StartedAt,EndedAt,RevokedAt,ReplacementSanctionId,IsActive
Session | 02_create_tables.sql | SessionId,AccountId,TokenHash,StartedAt,ExpiresAt,LastUsedAt,EndedAt,CloseReason,IpAddress,DeviceFingerprint,DeviceName,ClientVersion
VerificationCode | 02_create_tables.sql | VerificationCodeId,AccountId,Purpose,CodeHash,TargetEmail,IssuedAt,ExpiresAt,Attempts,Status
## procedimientos
usp_Block_Apply | 02_create_tables.sql
usp_Block_Delete | 02_create_tables.sql
usp_FriendRequest_Delete | 05_create_friends.sql
usp_FriendRequest_Delete | 20_friend_request_delete_rows_affected.sql
usp_Friendship_Delete | 05_create_friends.sql
usp_Mute_Delete | 02_create_tables.sql
usp_Room_Close | 02_create_tables.sql
usp_SocialLink_DeleteByAccount | 12_add_profile_icon_and_links.sql
