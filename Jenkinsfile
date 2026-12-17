// Jenkinsfile template for Unity 2021.3.45f2 (no Build Profiles).
// Builds the scenes enabled in File > Build Settings for each TARGET with
// Assets/Editor/CommandLineBuild.cs. See "Configuring a Legacy Unity Build Pipeline.docx".
//
// Unity 2021.3 notes:
// - Linux64 can build with IL2CPP on the Linux agent if the linux-il2cpp module is
//   installed. Win64 IL2CPP only builds on Windows, so the editor script uses Mono there.
// - Agent image modules (UNITY_INSTALLS): 2021.3.45f2:88f88f591b2e:windows-mono,webgl
//   (the same editor the lab's other 2021.3 projects use).
// - macOS (OSXUniversal) builds on the Mac mini (agent labels macos && arm64), with
//   Unity 2021.3.45f2 and its Mac build support installed through the Unity CLI.
//   The app runs natively on both Apple silicon and Intel Macs.
//   The app is ad-hoc signed and zipped. It is not notarized, so people open it with
//   right-click > Open the first time.
def buildDir(String target, String buildType) {
  def projectPrefix = (env.PROJECT_DIR == '.') ? '' : "${env.PROJECT_DIR}/"
  return "${projectPrefix}Builds/${target}/${buildType}"
}

pipeline {
  agent none
  environment {
    // Folder of the Unity project (the one with Assets and ProjectSettings),
    // relative to the repository root. '.' when the project is at the root.
    PROJECT_DIR = 'UnityProject2018'
    // Unity version, used for the editor path on both agents
    UNITY_VERSION = '2021.3.45f2'
  }
  options {
    // Declarative otherwise checks out on every stage that allocates an agent,
    // which would sync the project twice in each build cell. Checkout is done
    // explicitly in the Checkout stage instead.
    skipDefaultCheckout()

    // Keep archived artifacts only for the most recent build (Jenkins also always
    // keeps the last successful build's artifacts), but keep the build records,
    // including their console logs with the full Unity output, for the last 5 builds.
    buildDiscarder(logRotator(numToKeepStr: '5', artifactNumToKeepStr: '1'))
  }
  stages {
    stage("Build and test") {
      failFast true
      matrix {
        axes {
          axis {
            // Unity -buildTarget names. Remove the platforms this project doesn't ship.
            name 'TARGET'
            values 'Linux64', 'Win64', 'WebGL', 'OSXUniversal'
          }
          axis {
            // Add 'Development' to also build development players
            name 'BUILD_TYPE'
            values 'Release'
          }
          axis {
            name 'OS'
            values 'linux', 'macos'
          }
        }
        excludes {
          // macOS players build on the Mac mini, every other target on the Linux agent
          exclude {
            axis {
              name 'TARGET'
              values 'OSXUniversal'
            }
            axis {
              name 'OS'
              values 'linux'
            }
          }
          exclude {
            axis {
              name 'TARGET'
              notValues 'OSXUniversal'
            }
            axis {
              name 'OS'
              values 'macos'
            }
          }
        }
        // No agent at the matrix level: a matrix cell doesn't claim an
        // executor until the stage below has acquired the license lock.
        stages {
          stage("Licensed build") {
            options {
              // Stage-level options are applied BEFORE the stage's agent is
              // allocated, so cells queue for the lock on the controller
              // without holding an executor.
              lock('unity-license')
            }
            agent {
              label "${OS == 'macos' ? 'macos && arm64' : OS}"
            }
            stages {
              stage("Checkout") {
                steps {
                  checkout scm
                  // The repo stores textures/audio/models in Git LFS; a plain checkout
                  // leaves pointer files, which breaks the Unity import.
                  // Needs git-lfs installed on the agent image.
                  sh '''#!/bin/bash
                    set -e
                    git lfs pull
                  '''
                }
              }
              stage("Build") {
                steps {
                  // Fail a build that hangs (for example Unity waiting on a dialog or the license
                  // server) after 60 minutes, so it gives back the license lock and the agent.
                  // The timeout is here rather than in this stage's options so the time spent
                  // waiting for the lock doesn't count.
                  timeout(time: 60, unit: 'MINUTES') {
                    // Start from an empty output folder so files from earlier
                    // builds can't end up archived.
                    sh "rm -f 'build-${TARGET}_${BUILD_TYPE}.log'"
                    sh "rm -rf '${buildDir(TARGET, BUILD_TYPE)}'"

                    withCredentials([
                      string(
                        credentialsId: 'unity_license_serial',
                        variable: 'UNITY_LICENSE_SERIAL'
                      ),
                      usernamePassword(
                        credentialsId: 'unity_license_user',
                        usernameVariable: 'UNITY_USER',
                        passwordVariable: 'UNITY_PASSWORD'
                      )
                    ]) {
                      // Output Unity logs to standard output (/dev/stdout), remove the sign-in and
                      // write the result to the log file via tee.
                      // Runs under bash with pipefail so the step fails when Unity fails,
                      // instead of reporting tee's (always successful) exit code.
                      // -projectPath must be absolute: Unity 2017 rejects "-projectPath .".
                      sh '''#!/bin/bash
                      set -eo pipefail
                      # Unity prints its command line, sign-in included, in its log. Jenkins hides the
                      # credentials in the console but not in the archived log file, so replace them
                      # with **** before the log reaches the file.
                      redact_sign_in() {
                        awk 'function hide(line, secret,  out, i) {
                          if (secret == "") return line
                          out = ""
                          while ((i = index(line, secret)) > 0) { out = out substr(line, 1, i - 1) "****"; line = substr(line, i + length(secret)) }
                          return out line
                        }
                        { print hide(hide(hide($0, ENVIRON["UNITY_PASSWORD"]), ENVIRON["UNITY_LICENSE_SERIAL"]), ENVIRON["UNITY_USER"]); fflush() }'
                      }
                      DEV_FLAG=""
                      if [ "$BUILD_TYPE" = "Development" ]; then DEV_FLAG="-devBuild"; fi
                      # The Mac mini runs the editor directly; the Linux agent needs a virtual display.
                      # Unity is installed per user on the Mac mini, under ~/Unity/Hub/Editor like on Linux.
                      # UNITY_EDITORS can point at another install folder.
                      if [ "$OS" = "macos" ]; then
                        UNITY="${UNITY_EDITORS:-$HOME/Unity/Hub/Editor}/$UNITY_VERSION/Unity.app/Contents/MacOS/Unity"
                        LAUNCH=()
                        # The Mac editor can't open /dev/stdout as its log ("Unable to open log
                        # file, exiting."); "-" is Unity's own way to log to the console.
                        LOG_FILE="-"
                      else
                        UNITY="$HOME/Unity/Hub/Editor/$UNITY_VERSION/Editor/Unity"
                        LAUNCH=(xvfb-run --auto-servernum --server-args='-screen 0 1024x768x24' dbus-launch)
                        LOG_FILE=/dev/stdout
                      fi
                      "${LAUNCH[@]}" "$UNITY" \
                      -username "$UNITY_USER" \
                      -password "$UNITY_PASSWORD" \
                      -serial "$UNITY_LICENSE_SERIAL" \
                      -batchmode \
                      -nographics \
                      -quit \
                      -projectPath "$PWD/$PROJECT_DIR" \
                      $DEV_FLAG \
                      -buildTarget "$TARGET" \
                      -buildType "$BUILD_TYPE" \
                      -executeMethod CommandLineBuild.Build \
                      -logFile "$LOG_FILE" | redact_sign_in | tee "build-${TARGET}_${BUILD_TYPE}.log"
                      '''
                    }
                  }
                }
                post {
                  always {
                    archiveArtifacts artifacts: "build-${TARGET}_${BUILD_TYPE}.log", allowEmptyArchive: true, fingerprint: true
                  }
                }
              }
              stage("Sign and pack") {
                when {
                  environment name: 'TARGET', value: 'OSXUniversal'
                }
                steps {
                  // No Apple Developer ID: sign ad hoc so Apple silicon Macs will start the app,
                  // then zip it with ditto, which keeps the bundle's permissions and links.
                  withEnv(["BUILD_DIR=${buildDir(TARGET, BUILD_TYPE)}"]) {
                    sh '''#!/bin/bash
                    set -eo pipefail
                    APPS=("$BUILD_DIR"/*.app)
                    APP="${APPS[0]}"
                    if [ ! -d "$APP" ]; then echo "No .app found in $BUILD_DIR"; exit 1; fi
                    codesign --force --deep --sign - "$APP"
                    codesign --verify --deep --strict "$APP"
                    rm -f "$BUILD_DIR-macOS.zip"
                    ditto -c -k --keepParent "$APP" "$BUILD_DIR-macOS.zip"
                    '''
                  }
                }
              }
              stage("Archive") {
                steps {
                  script {
                    def outDir = buildDir(TARGET, BUILD_TYPE)
                    if (TARGET == 'OSXUniversal') {
                      // The signed, zipped app from "Sign and pack"
                      archiveArtifacts artifacts: "${outDir}-macOS.zip", allowEmptyArchive: false, fingerprint: true
                    } else {
                      archiveArtifacts artifacts: "${outDir}/**/*", allowEmptyArchive: false, fingerprint: true
                    }
                  }
                }
              }
            }
            post {
              cleanup {
                // Delete the whole workspace after every build, Unity's Library folder included,
                // so the agents don't run out of disk. cleanWs leaves the @tmp and @script folders
                // next to the workspace, so those are removed too. deleteDir runs on the agent itself,
                // so this works the same on Linux, macOS and Windows. A cleanup problem never fails the build.
                catchError(buildResult: 'SUCCESS', stageResult: 'SUCCESS') {
                  cleanWs(deleteDirs: true, notFailBuild: true)
                  dir("${env.WORKSPACE}@tmp") { deleteDir() }
                  dir("${env.WORKSPACE}@script") { deleteDir() }
                }
              }
            }
          }
        }
      }
    }
  }
}
