cobra ( https://github.com/spf13/cobra ) & pflags ( https://godoc.org/github.com/spf13/pflag )

CLI (Command Line Interface) 로 입력되는 실행 parameter 처리 library
command 아래 command 를 둘 수 있음 ( 예 : myapp  cmd_lv1  cmd_lv2  … )
각 command 에는 5개의 stage 가 있다고 가정하고 순차적으로 실행
PersistentPre / Pre / Run / Post / PersistentPost
사용자가 구현해서, 할당 ( 함수명 마지막에 ‘E’ 붙은 것은 error 를 리턴한다는 의미 )
<State>Run[E]  func( cmd *Command, args []string ) [error]
예)	PersistentPreRun	func( cmd *Command, args []string )
		PersistentPreRunE	func( cmd *Command, args []string ) error
		Run			func( cmd *Command, args []string )
		RunE			func( cmd *Command, args []string ) error

command 에 해당되는 flag 설정 가능
기본적으로 full-syntex 와 1글자 지원 ( --full_syntex 또는 -f )
자동처리 : 최상단에 help command 추가, 모든 command 에 ( --help , -h ) flag 추가
--help : 해당 command 의 모든 subcommand 들과 subcommand 에 해당되는 flag 출력
Persistent flags : 지정된 command 를 포함, 하위 command 까지 flag 적용 가능
var pFlags *FlagSet := Cmd.PersistentFlags()	// Cmd : *cobra.Command
Local flags : 지정된 command 에만 flag 적용 가능
var pFlags *FlagSet := Cmd.Flags()		// Cmd : *cobra.Command

source generating 기능 있음
cobra 설치 : go install github.com/spf13/cobra/cobra
myapp 초기화 : cobra init github.com/maffa73/myapp
myapp 에 command 추가 : main.go 가 있는 path 로 이동후
myapp display : cobra add display
myapp display detail : cobra add detail -p ‘displayCmd’


소스에서 직접 구현

Command 생성 (각 항목은 command.go 에서 type Command struct 참조)
var mainCmd = &cobra.Command{	// Sub-Command 없을 때 (leaf Command}
	  Use: "command 이름", Short: "짧은 설명", Long: `긴 설명`,
	  PreRunE: func(cmd *cobra.Command, args []string) {
		myapp_pre_run(cmd *Command, args []string) error
	  },
	  RunE: func(cmd *cobra.Command, args []string) {
		myapp_run(cmd *Command, args []string) error
	  },
	  PostRunE: func(cmd *cobra.Command, args []string) {
		myapp_post_run (cmd *Command, args []string) error
	  },
	  // Flag 설정은 여기 ( 아래 “Command 의 flag 설정“ 참조 )
	  …
}

Command 의 flag 설정
Command 의 FlagSet 얻기 : func (c *Command) PersistentFlags() *flag.FlagSet
FlagSet 에 추가 : Type = Bool, Int32, Int64, Float32, Float64, String
func (f *FlagSet) <Type>VarP(p *string, name, shorthand string, value string, usage string)
func (f *FlagSet) <Type>Var( p *string, name                string, value string, usage string)
		p : flag 값을 보관할 변수
		name : flag 이름 ( 예 : “file” 일 경우, CLI 입력시 “--file” )
		shorthand : flag 이름 ( 예 : “f” 일 경우, CLI 입력시 “-f” )
		value : default 값
		usage : 화면에 출력할 메시지

예) mainCmd := &cobra.Command{Use: "rootcmd"}	// mainCmd 정의
	  flags := mainCmd.PersistentFlags()			// mainCmd 의 FlagSet 얻기
	  flags.BoolVarP (&boolVar, “init”, “i”, “”, “usage : init”)	// FlagSet 에 “init” flag 추가
	  flags.StringVarP (&strVar, “file”, “f”, “”, “usage : file”)	// FlagSet 에 “file” flag 추가
	  flags.Int64VarP (&intVar, “cnt”, “c”, “”, “usage : cnt”)	// FlagSet 에 “cnt” flag 추가
	  flags.Float64VarP (&fVar, “amt”, “a”, “”, “usage : amt”)	// FlagSet 에 “amt” flag 추가

Sub-Command 를 Main-Command 에 추가
func (c *Command) AddCommand(cmds ...*Command)

	mainCmd := &cobra.Command{Use: "rootcmd"}	// mainCmd 정의
subCmd := &cobra.Command{Use: "subcmd"}	// subCmd 정의
mainCmd.AddCommand( subCmd )		// mainCmd 에 subCmd 추가
( CLI 입력시 :  <실행파일명>  rootcmd  subcmd )


Example

CLI 구성 : 아래와 같은 6종류의 command / flag 를 지원
“test_proc”  “pkg_name”  “start”
“test_proc”  “pkg_name”  “start”  --init  ( true | false )
“test_proc”  “pkg_name”  “start”  -i  ( true | false )
“test_proc”  “pkg_name”  “stop”
“test_proc”  “pkg_name”  “stop”  --wait  30
“test_proc”  “pkg_name”  “stop”  -w  30

main.go
mainCmd := &cobra.Command{Use: "test_proc", …}	// mainCmd 정의 (실행파일명)
main.Cmd.AddCommand( pkg.Cmd() )		// mainCmd 에 pkgCmd 추가
mainCmd.Execute()				// CLI 에 해당되는 function 호출

package 내부 top-level
pkgCmd := &cobra.Command{Use: "pkg_name", …}	// pkgCmd 정의
func Cmd() *cobra.Command {
	pkgCmd.AddCommand( startCmd() )		// pkgCmd 에 “start” Cmd 추가
	pkgCmd.AddCommand( stopCmd() )		// pkgCmd 에 “stop” Cmd추가
	return pkgCmd
}

package 내부 start command ( “stop” command 에 wait flag 추가하는 것도 유사함 )
// “start” Cmd 정의 ( leaf-command 이므로, 실제 수행할 함수 지정 필요 )
// 지정가능함수 : PersistentPreRun(E), PreRun(E), Run(E), PostRun(E), PersistentPostRun(E)
// ( 함수명 마지막에 ‘E’ 없는 것은 리턴이 없고, ‘E’ 붙은 것은 error 를 리턴한다 )
pkgStartCmd := &cobra.Command{Use: "start”, …}
func startCmd() *cobra.Command {
	flags := pkgStartCmd.Flags()			// “start” Cmd 의 FlagSet 얻기
	// “start” Cmd 에 “init” flag 추가
	flags.BoolVarP( &initFlag, "init", "i", false, "Whether program need init" )
	return pkgStartCmd
}

