I know interactive mode contains: MOTION, MOTION and MOTION_WITH_TOUCH. Touch mode support horizontal or vertical touch, 
but MOTION_WITH_TOUCH mode only  support horizontal touch.  

i create vrlibrary by code thiese:
  
 `mVrLibrary = MDVRLibrary.with((Activity) getContext())
                .displayMode(MDVRLibrary.DISPLAY_MODE_NORMAL)
                .eyePickEanbled(true)
                .interactiveMode(MDVRLibrary.INTERACTIVE_MODE_MOTION_WITH_TOUCH)
                .asVideo(new MDVRLibrary.IOnSurfaceReadyCallback() {
                    @Override
                    public void onSurfaceReady(Surface surface) {
                        mVrMediaplayer.setSurface(surface);
                    }
                })
                .ifNotSupport(new MDVRLibrary.INotSupportCallback() {
                    @Override
                    public void onNotSupport(int mode) {
                        String tip = mode == MDVRLibrary.INTERACTIVE_MODE_MOTION
                                ? "onNotSupport:MOTION" : "onNotSupport:" + String.valueOf(mode);
                        Toast.makeText(getContext(), tip, Toast.LENGTH_SHORT).show();
                    }
                })
                .pinchEnabled(true)
                .directorFactory(new MD360DirectorFactory() {
                    @Override
                    public MD360Director createDirector(int index) {
                        return MD360Director.builder().setPitch(0).build();
                    }
                })
                .projectionFactory(new IMDProjectionFactory() {

                    @Override
                    public AbsProjectionStrategy createStrategy(int mode) {
                        switch (mode) {
                            case CUSTOM_PROJECTION_FISH_EYE_RADIUS_VERTICAL:
                                return new MultiFishEyeProjection(0.745f, MDDirection.VERTICAL);
                            default:
                                return null;
                        }
                    }
                })
                .barrelDistortionConfig(new BarrelDistortionConfig().setDefaultEnabled(false).setScale(0.95f))
                .build(mVrSurfaceView);`